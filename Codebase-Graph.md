# Graph Report - src  (2026-11-16)

## Summary
- 20803 nodes · 35142 edges · 2745 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `ListContainer` - 3 edges
2. `ILootItemRepository` - 3 edges
3. `SetItemName` - 3 edges
4. `IWeatherService` - 3 edges
5. `UnstackAmount` - 3 edges
6. `PackItems` - 3 edges
7. `UnpackItems` - 3 edges
8. `RelocateItems` - 3 edges
9. `LootItemRepository` - 3 edges
10. `Perpetuum.Zones.Scanning.Results` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (75): AdminCommandHandlers.cs, RenameCorp(), RemoveFromChannel(), cmd(), AddToChannel(), ZoneCleanObstacleBlocking(), ZoneAddDecor(), ZoneAddDecorToLockedTile() (+67 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, ActualMassProperty(), AcceptVisitor(), CoreProperty(), CanBeKilled(), CalculateValue(), Build() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, SetRewardDivider(), SpawnRewardItems(), SetIssuerCorporationAndAllianceByConfigMission(), SendZoneNewMission(), GetTargetsInOrderOfCompletion(), GetTargetInProgress(), GetTargetInProgressByDisplayOrder() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, UpdateExtensionsCache(), ToString(), TransferCredit(), SetActiveRobot(), SendErrorMessage(), SendItemErrorMessage(), GetHomeBaseOrCurrentBase() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, catch(), CalculateTokensDrop(), CamouflageBonus(), WriteFQLog(), UpdateVisibilityOf(), UpdatePlayerVisibility(), UpdateCorporationOnZone() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, AcceptVisitor(), CopyZoneInfo(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), CheckPrimaryQuantityAndThrow(), if(), GetLevelMultiplier() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, WriteValueToDb(), ListPreviousAliases(), IsMember(), IsNameOrNickTaken(), IsAnyRole(), HasRole() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Create(), foreach(), OnUpdate(), OnTakeLoots(), OnRemovedFromZone() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, SwitchEventInfo(), SummonNpcEggZoneTarget(), SummonEggEventInfo(), ScanMaterialZoneTarget(), ScanMaterialEventInfo(), ScanContainerZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, ReadPoint(), ReadLong(), ReadLongArray(), ReadKey(), ReadInt(), ReadIntArray() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetTransactionHistory(), GetSumExtensionPointsSpent(), GetSumExtensionPointsSpentByCharacter(), EpForActivityLogEvent(), catch(), CalculateCurrentEp() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleModuleUse(), HandleLockUnit(), HandleGetTerrainLockParameters(), HandleGetModuleInfo(), HandleGetMyRobotInfo(), HandleReleaseLoot(), HandlePutLoot() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, switch(), SummonNpcEggMissionTarget(), KillDefinitionMissionTarget(), ItemSupplyRandomTarget(), PopNpcRandomTarget(), PopNpcMissionTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, SendPBSDockingBaseDeleteToProduction(), SendPBSDockingBaseCreatedToProduction(), LazyInitConstructionRadiusByEgg(), LazyInitBlockingRadiusByEgg(), IsExpiringBaseOrEgg(), IsBaseOrEgg(), ValidatePBSNodePlacing() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, InsuranceDelete(), InitProcessor(), RemoveFacility(), Refine(), RefineQuery(), while(), GetRunningProduction() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, AddInvite(), Update(), using(), GetLeaveTime(), GetJoinEnd(), GetJoinTime() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, InitConnected(), if(), PBSRefineryFacility(), PBSPrototyperFacility(), ProcessInfo(), ProcessConnectionInfo() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): Outpost.cs, SetEffectBonus(), SetDefenseStandingLimit(), SAPInfo(), SelectNextIntrusionStartTime(), GetSAPInfoDictionary(), GetOwnershipPrivateInfo(), GetOwnershipInfo() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, LookUpSecondaryDefinitionOrSelectItem(), LookUpPrimaryDefinitionOrSelectRandomCalibrationProgram(), LookupPrimaryDefinitionOrSetFromPools(), SearchForPossibleSpots(), SearchForMinimalAmountOfSpots(), SearchForMinimalAmountOfStructures(), Scale() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, WriteLog(), LogWrite(), Init(), IReinforceState, IncreaseReinforceCounter(), OnUpdate() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, return(), SendTargetStatusToGang(), SendTargetStatusToGangAsync(), AdvanceTarget_DockIn(), AddToInsertList(), AdvanceTarget_Alarm(), PrepareInfoDictionary() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, CacheMissionData(), while(), TryGetAgent(), TryGetMissionById(), GetRequiredExtensions(), GetRequiredMissions(), GetPossibleMineralDefinitions() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_scan_container(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_spawn_item(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_pop_npc() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, SetTax(), StoreTax(), SendMarketItemBoughtMessage(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), PerpetuumException(), GetWeekStart() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, TrashMe(), TakeOver(), switch(), ToDictionary(), OnUpdate(), OnInsertToDb() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, Perpetuum.Zones, IsWithinOrEqualRange(), Normalize(), OffsetInDirection(), IsValid(), IsInRangeOf3D(), IsTileChange() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, ActiveModule, Perpetuum.Modules, OnAction(), OnError(), OnStateChanged(), IModuleState (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, SendZoneAdvanceGroupOrder(), ScaleTargets(), select(), ChooseNpcRace(), AddStaticInfoDictionary(), CleanUpAllTargets(), AddParticipantsToInfo() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitModules(), ToDictionary(), UseItem(), UpdateVisibilityOf(), FindModuleByCategoryFlag(), EmptyRobot(), FullArmorRepair() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, if(), HandleRsaPacket(), HandleRequest(), ForceQuit(), Factory(), Disconnect() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, ToDictionary(), SetWeight(), return(), SendEventToNetwork(), RemoveConnectedObject(), Perpetuum.Zones.PBS.Connections (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetInt32(), GetGuid(), GetInt16(), GetFloat(), GetByte(), for() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): SeasonRepository.cs, GetCurrentPoints(), foreach(), GetActivityRates(), GetClaimedTierIds(), InsertRedeemableItem(), HasFutureClone(), GetTiers() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, var(), while(), RefreshCache(), RedeliverLeaderboardRewards(), RecordActivity(), Perpetuum.Services.Seasons (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, HandleRequest(), DrawMissionTargetsOnGraphics(), DrawMissionByLevels(), DrawMissionTargetLog(), CreateStructuresMap(), CreatePlantsMap(), CreatePlayersMap() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, UpdatePositionByStructureEid(), while(), Perpetuum.Services.MissionEngine.MissionTargets, PostLoadedAsConfigTarget(), ModifyWithRecord(), GetClone(), GenerateName() (+24 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, IsInDockingRange(), IsDockingAllowed(), if(), GetOwnerRefundMultiplier(), GetMarketOrThrow(), GetItemShop() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, TryActivate(), StrongholdExitRift(), StrongholdEntryRift(), SetTarget(), SetDespawnTime(), RiftNpcGroupInfo (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, ToString(), SetRunningProductionId(), ToDictionary(), LoadById(), ListCalibratedLines(), IsDeletable(), IsAtZero() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalculateFinalTimeMultiplier(), CalculateFinalMaterialMultiplier(), CalculateFinalProductionTimeSeconds(), catch(), CancelProduction(), CalibrateLine(), CalculateProductionPrice() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, AddPseudoThreat(), AddAssistThreat(), AcceptVisitor(), ShouldFlee(), switch(), ProcessIndustrialTarget(), Perpetuum.Zones.NpcSystem (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendStream(), AppendPosition(), AppendPoint(), AppendObject(), ReadUtf8String(), Skip(), ReadInt() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, ProductionStabilityLoss(), ProcessStabilityChange(), ProductionStabilityGain(), OnIntrusionSiteInfoUpdated(), InsertProductionLog(), InsertIntrusionLog(), values() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetProductionTimeSeconds(), GetMaterialExtensionBonus(), GetPercentageFromAdditiveComponent(), MyMissionLocationId(), OnLoadFromDb(), Perpetuum.Services.ProductionEngine.Facilities, SetConnected() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, Perpetuum.Zones.PBS.ProductionNodes, OnUpdateToDb(), PBSProductionFacilityNode(), WarmupEnergyState(), ToDictionary(), TryCollectCoreConsumption() (+21 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, RetrieveTransportAssignment(), Perpetuum.Services.MissionEngine.TransportAssignments, PerpetuumException(), CleanUpExpiredAssignmentsAsync(), CharacterDeleted(), CancelWaitingTransportAssignment(), CleanUpExpiredAssignments() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, ProcessNewLocks(), OnOwnerPropertyChanged(), Perpetuum.Zones.Locking, OnLockStateChanged(), foreach(), AddLock() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, IMarketOrderRepository, GetOrdersToCleanup(), if(), UpdatePrice(), values(), UpdateQuantity() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, DockInMissionTarget(), AcceptVisitor(), KillDefinitionMissionTarget(), FindArtifactMissionTarget(), FetchItemMissionTarget(), HarvestPlantMissionTarget() (+20 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IsReinforced(), IsFullyConstructed(), IPBSUsesCore, IPBSReinforceHandler, TryCollectCoreConsumption(), TakeOver() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, WriteLocalChatLog(), ZoneSession(), WritePacketLog(), catch(), CancelLogout(), BeamsMonitor(), Disconnect() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, GetProximityCheckInterval(), GetProbeRegistrationInfo(), GetProximityBoard(), UpdateVisibility(), Perpetuum.Zones.ProximityProbes, OnInsertToDb(), OnUpdateToDb() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, MissionTargetAdvanceByType(), MissionTargetAdvanceById(), lock(), if(), MissionTargetAdvancedSingle(), MissionTargetAdvancedAsync() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, CastVote(), CanSetVoteTopic(), CanStartVote(), Get(), DeleteVote(), Create(), foreach() (+19 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CalculateMaterialMultiplier(), GetAdditiveComponentForTime(), foreach(), GetAdditiveComponentForMaterial(), EndPrototype(), GetTimeExtensionBonus() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): Character.cs, LogTransaction(), if(), GetWallet(), SetExtension(), SetExtensions(), RemoveAccountIdFromCache(), GetSocial() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, AddViewer(), CashInCreditForDocument(), RemoveFromAllDocuments(), Perpetuum.Groups.Corporations, RegisterCharacterToDocument(), UnRegisterCharacterFromDocument() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, DeleteChannel(), DiscordPinnableMessage(), DiscordPayload, Announcement(), UnBan(), while(), PinnedAnnouncement() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, IBulletinHandler, GetNewBulletinEntries(), GetEntryOwner(), UpdateEntry(), PerpetuumException(), Perpetuum.Groups.Corporations (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertStringArray(), ConvertPosition(), ConvertString(), ConvertPositionArray(), ConvertGenxyString(), ConvertDictionary(), ConvertExpandoObject() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Container.cs, TraverseForStructureRootEid(), TrashItems(), UnstackItem(), RemoveItemFromTree(), RemoveChild(), RemoveItemByDefinition(), IsLogSkipped() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, Zone(), Update(), ToString(), Stop(), Start(), SetGang(), RemoveUnit() (+18 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyQuantityFromPrimaryLink(), TryCopyDefinitionFromPrimaryLinkedTarget(), SetSecondaryDefinitionFromMissionItemsPool(), SetTargetPosition_RandomTarget(), SetPrimaryDefinitionFromItemPools(), SetDefinitionAsNpcFromPool(), SetDefinitionAsCPRGFromPool() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, AddObjectiveRow(), AddLeaderboardRow(), RemoveObjectiveRow(), RawSqlChange(), Perpetuum.AdminTool.ViewModels, RemoveLeaderboardRow(), Next() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, WriteLog(), TryWithdrawCredit(), SendProductionEventToCorporationMembersOnCommitted(), SendProductionEventToCorporationMembers(), return(), SetPause(), PerpetuumException() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetWinnerCorporation(), GetPlayerScore(), GetPlayersWithScore(), GetPlayerTopScores(), SAP(), Perpetuum.Zones.Intrusion, RemovePlayerInfo() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, return(), PublishMessage(), OnRespawn(), OnSafeDespawn(), Perpetuum.Zones.NpcSystem, AnnouceRespawn() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, AcceptVisitor(), GetOrLoadParentEntity(), LoadParentEntity(), IsCategory(), OnDynamicPropertiesUpdated(), OnInsertToDb(), OnLoadFromDb() (+17 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, OnObjectiveFilterChanged(), LoadAsync(), OnIsExportingChanged(), ExportAsync(), QueueSaveLeaderboardReward(), OnSelectedTabIndexChanged(), Perpetuum.AdminTool.ViewModels (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, IsLockValidTarget(), if(), GetValidLocks(), IndustrialAI(), while(), foreach() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, while(), SetSpeedHigh(), ProcessPlants(), ResetState(), ScanZone(), CorrectZone() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), ToDictionary(), SetPBSObjectHelper(), SetOnlineStatus(), SendNodeUpdate(), SaveHelpersToDb() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, TryCreateMission(), Update(), StartMission(), MissionInProgressCollector(), GetRunningMissionsInfo(), MissionBonus(), Initialize() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfGreaterOrEqual_throws_at_and_above_the_comparer(), ThrowIfLess_throws_only_when_strictly_less(), ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfNotNull_invokes_the_exception_action_before_throwing(), GuardTests, ThrowIfNullOrEmpty_rejects_null_and_empty() (+16 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, JoinChannel(), LeaveAllChannels(), LeaveChannel(), KickOrBan(), SetTopic(), PinnedAnnouncement() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, DoSpawning(), Enter(), FindSpawnPosition(), Exit(), SpawnState(), SetSpawnDelay() (+15 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, GetOrThrow(), CheckUniqueModule(), EquipModuleOrThrow(), GetModule(), UpdateRelatedProperties(), ToDictionary(), Perpetuum.Robots (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, TryGetLinkedTargetOrderForContainer(), while(), Update(), TryGetLinkedTargetOrder(), SubmitItemToKiosk(), Perpetuum.Services.MissionEngine, SignalParticipationByLocking() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, DealDamageToPosition(), AddProperty(), CheckAccuracy(), AcceptVisitor(), VisitLock(), UpdateProperty() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, switch(), PlaceOneType(), SaveInfoAsync(), SendDrawFunctionFinished(), CleanUpOneSpot(), DrawEllipseOnPoint() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, CastVote(), cast(), InsertVote(), GetVoteEntries(), GetVotesByGroup(), if() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, UpdateHostile(), Update(), WriteLog(), IsValidAttackPosition(), IsAttackable(), InitSelector(), IsLockValidTarget() (+15 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, GetNearestMineralPosition(), GetOffset(), GetValue(), GetTotalAmount(), GetHashCode(), for() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, TryGetDockingBaseEidForMarketEid(), Perpetuum.Services.MarketEngine, MarketHandler(), select(), Init(), if() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, RemoveFromRunningProductions(), RemoveFacilityFromCache(), InitProductionDescriptions(), GetFacility(), InitLoadFacilities(), if(), ProcessProductionsAsync() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, GetLock(), AcceptVisitor(), GenerateHeat(), ForceUpdate(), GetBeamType(), InitState(), LOSCheckAndCreateBeam() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.18
Nodes (22): FileSystem.cs, FileSystem.cs, AppendAllText(), AppendAllLines(), WriteAllBytes(), WriteAllBytesAndMD5(), WriteAllLines(), MD5SUM() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, TryCollectCoreConsumption(), PBSEffectNode(), PostCoreSubtract(), Perpetuum.Zones.PBS.EffectNodes, return(), OnUpdateToDb(), OnOnlineStatusChanged() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, ReturnReservedItems(), ResearchQuery(), ResearchLab, RemoveStorage(), RealMaxSlotsPerCharacter(), StartResearch(), GetAdditiveComponent() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, foreach(), AreaUpdateInfo(), CreateUpdatePacket(), Dispose(), AddUpdateInfo(), Perpetuum.Zones.Terrains (+14 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, catch(), AddItem(), AcceptVisitor(), AddLogEntry(), Perpetuum.Groups.Corporations, GetHangarStorage(), GetCorporation() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), select(), InsuranceInfoRecordToDictionary(), GetInsurancePrice(), GetInsuranceState(), GetInsuranceEndDates(), CheckInsuranceOnDeath() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyEffect(), AddInCombatWith(), DieAndDropLoot(), ApplyPvPEffect(), ApplySyndicateAreaEffect(), ApplySelfTeleportEnablerEffect(), Reload() (+14 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, CreateWarmUpEnergyState(), CreateActiveEnergyState(), CoreStateBase(), AddToDictionary(), ActiveCoreUserNodeState(), IEnergyStateFactory, GetCycleTimeMs() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_drill_mineral(), PerpetuumException(), Perpetuum.Services.MissionEngine.MissionTargets (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, InitGeoscanDocuments(), GetPeriodicMissions(), if(), InitArtifactInfos(), SetTriggeredMissions(), ResetMissionDataCache(), switch() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, SeasonRepository(), PackageRepository(), OpenSettings(), Perpetuum.AdminTool.ViewModels, foreach(), Logout(), MainViewModel() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, CacheRunningMissions(), AddNewMissionInProgress(), AdministrateNewMission(), AddMissionInProgress(), UpdateExpiredMissions(), SpawnStartItemsForConfigMissions(), SetMissionBonus() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): Item.cs, BuildPropertiesDictionary(), AcceptVisitor(), AddProperty(), GetChangedProperties(), GetOrThrow(), ComputeHeight(), CreateWithRandomEid() (+13 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, action(), areaAction(), GetPlantPositionsInArea(), GetMaterialTypeAtPosition(), GetAvailablePlantTypes(), GetMineralLayerOrThrow(), while() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), return(), if(), foreach(), Perpetuum.AdminTool.Export, AddEquipmentSetMembersAsync() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, AddToDictionary(), GetUpdateDictionary(), DropLootToZoneFromBase(), DropLootToZone(), Factory(), _pbsUnit_Dead(), OnUnitDamageTaken() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetItemWorkRangeOrDefault(), GetCoreConsumption(), GetCycleTimeMs(), GetCoreTransferred(), IsPlayer(), GetTransmitRadius(), IsPlaceableOutsideOfDockingbaseRange() (+13 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, AddExtensionPoints(), FreeLockedEp(), AddExtensionPointsSpent(), ExtensionSubscriptionStart(), CalculateCurrentEp(), GetLockedEpByAccount() (+13 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, InsertDynamicArtifacts(), GetStandingData(), GenerateMissionAtLocationReport(), Init(), UpdateMissionStructure(), using(), ReadMissionInProgressByGuid() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): Channel.cs, switch(), ToDictionary(), CheckPasswordAndThrowIfMismatch(), Perpetuum.Services.Channels, foreach(), Equals(), CreateNotificationMessage() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, GetDebugInfo(), CreateActiveEnergyState(), CreateWarmUpEnergyState(), DoExplosion(), GetCoreMinimumFromModules(), OnDead(), HandlePBSEvent() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, GetPrimaryLock(), GetLockPackets(), GetLocks(), GetLockByUnit(), SetPrimaryLock(), UnsubscribeLockEvents() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, InsertToDb(), GiveToVolunteer(), GetContainer(), Expired(), GiveUpAssignment(), RetrieveToBasePublicContainer(), PerpetuumException() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, Enter(), IsAttackable(), FindNewAttackPositionAsync(), GetPrimaryUnitLock(), foreach(), FindNewAttackPosition(), ToRetreatCombatDroneAI() (+12 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, CreateActiveEnergyState(), AcceptVisitor(), OnConnectionDeleted(), OnDead(), OnEnterZone(), OnOnlineStatusChanged(), IsGoodHighwayTarget() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, using(), SendErrorMessageToOwner(), Unpack(), StackMany(), Repair(), PackMany() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, Clone(), action(), CheckKillDistance(), foreach(), CubeAction(), DamageWallOnTile(), Equals() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BIsTicketForApp(), if(), Perpetuum.Services.Steam, SteamEncryptedAppTicket_BDecryptTicket(), ISteamManager, SteamManager() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, PinCodePacketBuilder(), SendLootListToLooters(), SendPacketToLooters(), PutLoots(), lock() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, CashIn(), RemoveItemsByCategoryFlags(), RemoveAll(), LoadDefaultMarketsToDictionary(), Perpetuum.Services.MarketEngine, MarketHelper() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, while(), UseRemoteChannel(), ReleaseRemoteChannel(), Update(), ProcessReleasedChannels(), OnRemoteChannelDeactivated() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, lock(), Enqueue(), if(), foreach(), SendByCorporationRole(), MessageSender() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): Mission.cs, foreach(), CheckRequiredStandingsToOtherAlliances(), Filter(), CollectMyTargets(), ToDictionary(), MatchStandingToLevel(), RandomMission() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, CanKick(), CanInvite(), GetGangData(), CompareGang(), Gang(), Factory() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, foreach(), ConsumeAmmo(), DoHarvesting(), CreateBeam(), OnGathererMaterial(), if() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, CheckCombatState(), CheckActiveModules(), BuildMessage(), DoChange(), CheckFieldTerminalRange(), CheckPvpState() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, while(), using(), return(), WaitForLootGenerator(), LogDockingBaseLoot(), if(), HandleDockingBaseDead() (+11 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Add(), DeleteAll(), Delete(), ILootItemRepository, GetAll() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithWinnerCorp(), WithSapDefinition(), WithOutpost(), WithOverrideRelations(), WithPoints(), StabilityAffectBuilder() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, BaseAI(), Enter(), Update(), ToHomeAI(), WriteLog(), ToEscortIndustrialDroneAI() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCategoryInventory_Click(), PickPrototypeAttribute_Click(), PickCategoryLeg_Click(), PickCategoryChassis_Click(), PickCalibrationAttribute_Click() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, return(), IsWallInLastFewStates(), Perpetuum.Zones.Terrains.Materials.Plants, PlantInfo, IsPlantOnMaximumState(), UnHealPlant() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, AddDefinitionConfigAsync(), AddBeamAssignmentAsync(), AddAggregateValuesAsync(), AddComponentsAsync(), Perpetuum.AdminTool.Export, foreach() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): IFileSystem.cs, IFileSystem.cs, Perpetuum.IO, MD5SUM(), IFileSystem, MoveFile(), WriteAllBytes(), ReadAllLines() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, while(), unchecked(), ToBool(), ToFixedFloat(), ToInt(), ToByte(), CosineInterpolate() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, if(), ApplyDespawn(), DoDespawnAction(), using(), UpdatePlayerState(), transaction() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, ToString(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, SpawnRandom(), ResetSpawnTimer(), UpdatePresence(), IsSpawned() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, ToClient(), ToAccount(), ToAll(), ToCharacter(), WithOk(), WithEmpty(), WithException() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, switch(), UpdateState(), WriteNPCStateAnnouncerLog(), GetStateMessage(), for(), GetOutpostName() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, for(), CreateNode(), AcceptVisitor(), OnNodeDecrease(), LoadMineralNodes(), MineralLayer(), MineralNode() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, BuildSummary(), BuildRobotItems(), BuildPartItems(), Cancel(), SaveAsync(), SeedTranslations(), OnCloneLegChanged() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddDirectPresenceToPosition(), Log(), IsEveryNTurn(), IsInSameGang(), IZoneMissionTarget, IsZoneOrPositionValid(), SendReportToMissionEngine() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, SaveToDb(), MissionBonus(), Perpetuum.Services.MissionEngine.MissionBonusObjects, return(), ToDictionary(), ToString() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, RemoveDespawnEffect(), Perpetuum.Units, IUnitDespawnHelper, if(), UnitDespawnHelper(), ToString() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): Npc.cs, UpdateVisibility(), using(), Tag(), return(), Perpetuum.Zones.NpcSystem, ShouldFlee(), OnDead() (+10 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): Container.cs, GetItem(), AddLogEntry(), CreateAndAddItem(), catch(), foreach(), Save(), return() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, RepairItems(), return(), Repair, foreach(), catch(), RealMaxSlotsPerCharacter() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, OnAction(), Perpetuum.Modules, RemoteControllerModule(), SetupEffect(), InitBandwidthHandler(), HasFreeBandwidthFor() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, OnPathFinderDebug(), while(), Perpetuum.PathFinders, ToString(), Node(), HasPath() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, HasLineOfSight(), FindNewSupportPositionAsync(), FindSupportPosition(), for(), Update(), ToAggressorAI(), SnapshotFriendlyPositions() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, ExportEntityAsync(), foreach(), MatchesFilter(), EntitiesViewModel(), OnIsLoadingChanged(), OnSelectedCategoryNodeChanged(), OpenNewItemDialogAsync() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, Perpetuum.Services.ProductionEngine, LoadFacilityEidsFromActiveZones(), LoadStorageEid(), LoadAllLiveFacilityEids(), ProductionLogList(), ReserveComponents_noSQL(), ProductionLogInsert() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, for(), CheckOneTileForSlope(), CalculateSlopeByAltitude(), CalculateBufferOffset(), VisitBlurTerraformingOperation(), TerraformingOperationVisitor, tileAction() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, DeleteAll(), Delete(), Add(), CreateLootItemFromRecord(), LootItem() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, StringFormatMethodAttribute(), PathReferenceAttribute(), Perpetuum, PublicAPIAttribute(), MeansImplicitUseAttribute(), HtmlElementAttributesAttribute() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleRespecToken(), HandleLottery(), HandleRequest(), HandlePaint(), LogRandomItemCreated(), if() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, Perpetuum.Services.MissionEngine.Missions, MissionStandingChangeCalculator(), MissionRewardItemSelector(), MissionRewardCalculator(), Init(), CollectStandingChanges() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): Market.cs, using(), RecordWeeklyRawMatPurchase(), MarketTaxHelper(), Market(), PayOutToSeller(), FiniteVendorBuyOrderTakesTheItem(), AddCentralBank() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, Enter(), ActiveCycleWork(), CoreUseHandler(), DelayedStartState(), AcceptVisitor(), WriteLog(), ToActiveState() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, LoadTree(), Perpetuum.EntityFramework, Update(), GetChildByDefinition(), Delete(), LoadByOwner() (+9 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, SetBody(), SetRegistration(), Rent(), ReadBody(), OnCreateTerraformProject(), IsRegistered(), OnCreate() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CleanupAllAttackers(), CheckMessage(), CheckReinforcements(), CheckState(), if(), OreNpcSpawner() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootService, LoadIntrusionLootInfos(), LoadNpcLootInfosFromDb(), LootGeneratorItemInfo(), Init(), IntrusionLootInfo() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, for(), CreateBeam(), DrillMineralEventInfo(), DoExtractMinerals(), using(), while() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Update(), WriteLog(), PBSEffectSupplier, OnEnterZone(), OnConnectionDeleted(), OnUpdate() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, CheckSubmitConditionsAndThrowIfFailed(), AddItem(), GetAssignmentInfo(), ClearAssignmentId(), OnDeleteFromDb(), Perpetuum.Containers, IsDeleteAllowed() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_scan_mineral(), GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_fetch_item(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionStructureTarget() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, for(), DoGetRelicListDictionary(), FindRelicPosition(), Update(), Stop(), Start() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, ExpiringPresence(), DynamicPresence(), ClearFlocks(), DynamicPresenceExtended(), OnFlockAdded(), OnFlockRemoved() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, EjectCargo(), catch(), foreach(), SetTurretType(), OnUpdate(), Save() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableSpots(), CountSelectableByType(), switch(), SetSelectableSpotAmount(), GetStaticObjectsFromZone(), FromRecord(), GetMissionSpotsFromUnitsOnZone() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, MarketOrder(), IsModifyTimeValid(), IsAffectsAverage(), PayBackBuyOrder(), if(), GetBaseEid() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetSpawnPosition(), GetHomePosition(), GetBehavior(), foreach(), for(), FlockFactory(), SpawnOriginSelector() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, RenewMaterial(), if(), NatureCube(), KillOnDistance(), ForEachInCube(), CleanPlantOnTile(), for() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): CustomDictionaryTests.cs, CustomDictionaryTests.cs, Perpetuum.Tests.Unit, InvalidRequiredInputDisablesDictionaries(), MissingEnglishWithBaseDisablesDictionaries(), MissingBasePreservesLegacySelectionIncludingEmptyLocal(), Create(), BadLocalAndUnrelatedJsonDoNotPreventOtherLanguagesLoading() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, OnGathererMaterial(), GenerateHeat(), OnAction(), Extract(), CreateBeam(), CalculateEp(), ConsumeAmmo() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, if(), AsRepackaged(), Build(), Create(), SetDamaged() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, Start(), Update(), AbortMissionByRequest(), SendRunningMissionListAsync(), RunningMissionList(), Perpetuum.Services.MissionEngine.MissionProcessorObjects (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, Update(), RemoveExpiredOrphansFromZone(), SessionlessPlayerTimeout(), RemoveFromZone(), Equals(), DoUpdate() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, using(), NextTimeSpan(), return(), Perpetuum, NextDouble(), NextInt() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, GenerateNewFlagsMap(), for(), DrawStringTopLeft(), foreach(), DrawPassableInGreen(), CreateTeleportDecorMaps(), DrawNpcFlocksOnGraphic() (+8 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadAllSeasonsAsync(), LoadActiveLast7DaysAsync(), LoadActivityRatesAsync(), LoadObjectivesAsync(), LoadObjectiveCompletionAsync(), LoadLeaderboardRewardsAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, if(), BlobEmissionRadiusProperty(), CalculateValue(), ConsumeAmmo(), BlobEmissionProperty(), AcceptVisitor() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, Every_rejected_keyword_is_reported_in_one_pass(), Absent_or_blank_input_reports_nothing(), An_unparseable_string_reports_nothing(), ConnectionStringSupportTests, A_string_the_driver_accepts_reports_nothing(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildInsertTier(), BuildInsert(), BuildInsertObjective(), BuildInsertLeaderboardReward(), BuildDeleteObjective(), BuildActivate(), BuildDeactivate() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, Perpetuum.Zones.Terrains, HasFlag(), if(), LayerTypeFlags(), Any(), for() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnSaveClick(), OnNewClick(), OnDiscardClick(), OnDeleteClick(), OnReloadClick(), InitializeComponent() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnFilterTextChanged(), FlocksViewModel(), MatchesFilter(), catch(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, IsEmail(), GetLines(), IsAttributeName(), if(), return(), IsNickAllowedForPlayers() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsRecalculatingChanged(), OnIsLoadingChanged(), LoadAsync(), if(), UpdateSinkWarning() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), LoadAsync(), GetFirstLevelChildren_(), Load() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadDefinitionConfigs(), LoadAll(), TryGet(), Perpetuum.EntityFramework, Exists(), CountNonEnabledDefinitions() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, ExportTemplateAsync(), Discard(), CanExport(), ReloadAsync(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, CheckReinforcements(), CheckMessage(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetHomePos(), GetNextWave(), if() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, AddPBSBase(), GetFacilityAndCheckDocking(), Update(), return(), Start(), Stop() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Send(), Perpetuum.Zones, PutInt(), Reset(), AppendLong(), AppendInt() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherInfo(), SetCurrentWeather(), Subscribe(), Update(), GetCurrentWeather(), for() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, BuildTopicFromState(), Abbreviate(), BuildChatAnnouncement(), UpdateState(), Perpetuum.Services.EventServices.EventProcessors, switch(), Strip() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, GetNextRelicType(), catch(), FindRelicPosition(), ForceSpawnRelicAt(), Start(), RollNextSpawnTime(), Stop() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, Init(), FlushLogInfos(), foreach(), if(), EnqueSuccesLogInfo(), catch() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): Gate.cs, OnDamageTaken(), IsVisible(), OnRemovedFromZone(), OnEnterZone(), GetUnitsWithinRange2D(), AcceptVisitor(), GetDebugInfo() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteFloatBytes(), WriteDecimal(), WriteEscapedString(), WriteArray(), ToString(), Dispose(), Perpetuum.GenXY (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, UnlockedSpark(), switch(), ResetSparks(), SendSparksList(), PerpetuumException(), GetActiveSparkId(), ActivateSpark() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, ApplyEffect(), AcceptVisitor(), Perpetuum.Zones.Teleporting, SetDespawnTime(), SetCooldownInterval(), OnUpdate() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithDurationModifier(), WithCorePerTick(), SetType(), WithCorporationEid(), WithTargetSelector(), WithToken(), WithRadiusModifier() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveDefaultUnit(), GetAll(), if(), Perpetuum.Zones.ZoneEntityRepositories, IZoneUnitService, ZoneUnitServiceFactory() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RandomPresence(), Update(), SpawnRandomFlock(), RemoveFlock(), foreach(), for() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, CheckOneTileBySlope(), AreaTestProgramCodeSourceMethod(), CalculateSlopeByAltitude(), ZoneTerraformTest, TryDoOperationAndCheckAffectedBySlope(), while(), using() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, GetCommon(), foreach(), Get(), GetAllSparkTeleports(), DeleteAndInform(), DeleteAllSparkTeleports() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, RemoveFromZone(), UpdatePlayerVisibility(), ToDebugDictionary(), GetPosition(), AbstractRelic, GetLifeSpan(), BuildAndAddToZone() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, CheckDeploymentAndThrow(), AddProperty(), ApplyFieldEffect(), ApplyEffect(), SetDespawnTime(), OnUpdate() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, ContainsOrPending(), AddEffect(), CanApplyEffect(), Apply(), ProcessExpiredEffects(), GetEffectsByCategory(), Perpetuum.Zones.Effects (+7 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, Perpetuum.Services.Channels.ChatCommands, SeasonActivate(), SeasonAddObjective(), SeasonAddTier(), SeasonDeactivate(), SeasonAddRate(), SeasonCreate() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), UpdateDecorSql(), SampleDecorEnvironment(), Perpetuum.Zones.Decors, InsertDecorSql(), IDecorHandler (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, ChannelMember(), ChannelMemberRepository, Delete(), Insert(), GetAllByCharacter(), if() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, AddMember(), AddNewCharacter(), DefaultCorporation(), GetBySchool(), return(), GetFreelancerCorporation() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, Get(), GetAll(), DeleteAll(), Factory(), DeleteById(), if() (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, ToAggressorAI(), Point(), SelectScreenFriendly(), Perpetuum.Zones.NpcSystem.AI, IsValidCoverPosition(), Update(), FindScreenPath() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, foreach(), Perpetuum.Units.DockingBases, GetStationService(), GetTrainingDockingBase(), LoadUnit(), LoadUnitOrThrow(), GetPublicContainer() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, Perpetuum.PathFinders, RegisterDebugHandler(), ToString(), return(), FindPath(), PathFinderNodePassableHandler() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, Init(), GetStandingsList(), GetStandingLogs(), GetReputationFor(), CreateStandingsHolder(), TryGetStanding(), ReloadStandingForCharacter() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository(), if(), using(), TierDistributionRow(), public(), LeaderboardEntryRow(), return() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): Area.cs, GetRandomPosition(), GetPositions(), FromRectangle(), ForEachXY(), GetHashCode(), GetOffset(), ToString() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Delete(), for(), AcceptVisitor(), if(), GravelLayer(), GravelConfiguration() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, Perpetuum.Services.Sessions, IsOnline(), OnSessionDisconnected(), OnSessionRsaKeyReceived(), OnConnectionAccepted(), Start(), switch() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, CalculateVolume(), EntityDefault(), Exists(), Get(), TryGet(), ToDictionary() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetLevel(), GetEP(), GetByNameFromDB(), GetID(), GetFaction(), CreateRelicInfoFromRecord() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, RedeemPackBySelection(), SetRedeemed(), ToDictionary(), RedeemableItem(), GetAll(), Activate(), CreateItems() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), SendInfoToCharacter(), if(), GetPublicContainer(), Perpetuum.Units.FieldTerminals, OnRemovedFromZone() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SuggestNextDefinition(), RemoveSelected(), ResolveName(), SaveAll(), ReloadAsync(), OnSelectedRowChanged(), NpcLootViewModel() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, Perpetuum.AdminTool.ViewModels, LoadSetDetailAsync(), OnSelectedSetChanged(), OnThresholdPropertyChanged(), EquipmentSetsViewModel(), RenameSet(), RemoveMember() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): AStarFinderReusable.cs, AStarFinderReusable.cs, if(), Backtrace(), GetNeighbors(), foreach(), for(), AStarFinderReusable (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetDescription(), Perpetuum.Zones.Teleporting, SetActive(), SelectTypeByZones(), if(), Factory(), UseTimeout() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): Egg.cs, AcceptVisitor(), RemoveFromZone(), Egg(), Perpetuum.Zones.Eggs, EndProgressBar(), OnUpdate(), SendBeamToPlayer() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, LoadFlocks(), OnWaveSpawn(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, ClearFlocks(), CreateAndAddFlock() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, Perpetuum.Tests.Unit, The_command_type_is_inferred_from_whether_the_text_contains_a_space(), The_default_timeout_is_thirty_seconds(), Parameters_are_passed_through_by_name(), Timeout_is_propagated_to_the_command(), A_null_parameter_value_is_sent_as_DBNull() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, InvalidOperationException(), Init(), GetContainer(), using(), WaitForStop(), WriteCommandsToFile(), switch() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, while(), OnRemoveSelectedClick(), OnVmPropertyChanged(), Perpetuum.AdminTool.Views, TranslationsView(), OnSaveClick(), foreach() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, Delete(), CreateStandingInfoFromRecord(), Perpetuum.Services.Standing, StandingRepository, StandingInfo(), InsertOrUpdate() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), switch(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IsValid(), NormalizeNoise(), KeepOutDist(), MineralNodeGeneratorBase() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, GetRelicInfo(), GetAll(), GetPosition(), GetRate(), CreateRelicSpawnInfoFromRecord(), RelicSpawnInfoReader() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, SimpleTileTerraformingOperation(), switch(), TerraformMultiModule(), Perpetuum.Modules.Terraforming, LevelTerraformingOperation(), GetTerraformingOperation() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, Create(), if(), GetByCorporation(), DefaultAlliance, GetCharacterMembers(), GetOrThrow() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetExplosionRadius(), AddProperty(), CalculateCleanDamages(), GetCleanDamages(), Perpetuum.Modules.Weapons, Initialize() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, OnZoneEffectRemoved(), InitCollection(), OnEnterZone(), if(), OnZoneEffectAdded(), GetEffects() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, if(), CreateGang(), GangManager(), Finish(), DisbandGang(), SetRole() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, IEscalatingPresenceFlockSelector, GetByPresence(), GetFlocksForPresenceLevel(), IEscalatingFlocksReader, GetMaxLevelForPresence(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), if(), Init(), OnEffectChanged(), OnApplyEffect(), EnergyStateFactory(), ActiveWork() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnUpdate(), SpawnFlock(), if(), for(), DynamicPoolPresence() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, OnRowPropertyChanged(), MatchesFilter(), OnFilterTextChanged(), catch(), RobotTemplateRelationsViewModel(), RemoveSelected(), ResolveTemplateName() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, while(), OnChassisDefinitionChanged(), CategoryFlagsMask(), for(), ModuleData, SerializeSlots(), Perpetuum.AdminTool.ViewModels (+6 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.29
Nodes (13): CustomDictionary.cs, CustomDictionary.cs, InvalidDataException(), GetDictionary(), ICustomDictionary, foreach(), if(), CustomDictionary() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetChildrenCount(), GetChildByDefinition(), CreateEntityFromRecord(), LoadTree(), LoadByOwner(), LoadRawTree(), Insert() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, GetMegaCorporationEids(), GetAllianceEidByCorporationEid(), GetCorporationName(), GetByAlliance(), GetAllianceName(), LoadCorporationInfo() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, if(), AddProperty(), foreach(), AcceptVisitor(), Perpetuum.Modules.RemoteControl, ItemPropertyModifier() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, AllianceNameOrNickTaken(), switch(), return(), IsAnyRole(), foreach(), GetAllianceEidByFractionString() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): Guard.cs, Guard.cs, ThrowIfTrue(), ThrowIfNullOrEmpty(), ThrowIfZero(), ThrowIfNotNull(), return(), ThrowIfFalse() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, UpdateDecorSql(), SpreadDecorDelete(), SampleDecorEnvironment(), foreach(), Perpetuum.Zones.Decors, Initialize(), InsertDecorSql() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, CreateRefineResult(), UpdateUsedComponents(), SpawnRequiredComponentsAdmin(), ToDictionary(), ToString(), Perpetuum.Services.ProductionEngine, ProcessComponentRequirement() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, CheckLinearPath(), DoAoeDamage(), DoAoeDamageAsync(), using(), UpdateCorporation(), Perpetuum.Zones, ToWorldPosition() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, UpdatePseudoThreats(), CallingForHelp(), foreach(), AddBodyPullThreat(), AddThreat(), return(), RemovePseudoThreat() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Start(), Factory(), foreach(), Perpetuum.Services.MissionEngine, if(), DoBeams() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, AcceptVisitor(), IsBetterThanOther(), OnInsertToDb(), if(), LookUpTargetFromConfig(), CheckTargetForForgeAndThrowIfFailed() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, UpdateOrDeleteItem(), while(), UpdateProgess(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion, IncrementPlayerScore() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Unsubscribe(), Subscribe(), OnSubscribe(), OnError(), Observable, OnCompleted() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, CanRefresh(), AddBasketItem(), RemoveBasketItem(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, if() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, AddEffectModifier(), MiningProbeAccuracy(), CalculateValue(), GeoScannerModule(), if(), ConsumeAmmo() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, The_longest_gap_survives_shorter_gaps_that_follow_it(), Silence_is_reported_against_a_threshold(), The_longest_gap_is_the_widest_interval_between_two_receives(), Receiving_data_resets_the_silence(), Silence_is_measured_from_the_last_received_data(), The_gap_still_in_progress_does_not_count_towards_the_longest() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): CombatDrone.cs, IsDetected(), AddThreat(), IsHostileFor(), IsHostilePlayer(), HasCommandBotPrimaryLock(), AcceptVisitor(), OnUpdate() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, RemoveFromZone(), PopRelic(), SetAlive(), SetLoots(), ToDebugDictionary(), Perpetuum.Services.Relics (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, foreach(), LoadPricingTraceAsync(), LoadGatherBreakdownAsync(), LoadOrdersAsync(), LoadCoveredMaterialsAsync(), LoadNicFlowAsync(), LoadDerivedMaterialsAsync() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, while(), return(), Perpetuum, CategoryFlagsExtensions(), GetCategoryFlagsMask(), GetCategoryFlagsTree() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.15
Nodes (13): Position.cs, for(), GetUlongHashCode(), GetRandomPositionInRange2D(), Equals(), if(), Point(), Position() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, ProcessLayerActions(), RunAction(), Start(), Stop(), Update(), lock() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadAgeBucketsAsync(), EconomyMarketHealthRepository(), if(), var(), LoadPriceIndexAsync(), LoadVelocityAsync() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, Perpetuum.Network, OnProcessOutputPacketData(), ReceiveCallback(), Send(), OnProcessOutputRawData(), IsConnected(), CreatePacket() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, Contains(), ExecuteNonQuery(), Cancel(), Dispose(), CreateParameter(), RemoveAt() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): Area.cs, Distance(), Contains(), FromRadius(), Equals(), for(), Intersect(), Union() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AddMissionInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects, Reset(), RemoveMissionInProgress(), NofRunningMissions(), IsMissionCurrentlyRunning() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, SaveLayers(), Perpetuum.Zones, Position(), FixZ(), CreateArea(), IsWalkableForNpc() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), NullMineralNodeRepository, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), GetAll() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, PresencesViewModel(), OnRowPropertyChanged(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), OnFilterTextChanged(), catch(), TryAddNew() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, foreach(), DeleteMail(), catch(), Perpetuum.Services.Mail, ListFolder(), NewMassMailCount() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, SwitchZoneDegrade(), LockOrUnlockZoneLayers(), if(), HandleLocalRequest(), SendMessageToAll(), foreach(), CheckRequiredArgLength() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, switch(), GetCharacterWizardInfo(), HardcodedLookUp(), if(), Perpetuum.Zones.Teleporting.Strategies, Factory() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, FindSpawnPosition(), foreach(), CheckMessage(), CleanupAllAttackers(), CheckState(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, OnPresenceExpired() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, ItemPropertyModifier(), AddOverheatEffect(), Decrease(), if(), Increase(), RemoveAllOverheatEffects() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, BuildSummary(), foreach(), CanSave(), Cancel(), Perpetuum.AdminTool.ViewModels, NewItemDialogViewModel(), nameof() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, NewPackage(), LoadAsync(), DeletePackage(), BuildEnglishNameMap(), LoadSelectedDetailAsync(), AddItem(), SaveNewPackage() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateGrid(), TerrainUpdateNotifier(), if(), Update(), Perpetuum.Zones.Terrains, foreach() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), CheckPvpState(), GetFieldTerminal(), while() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, if(), HostShutDownManager(), CreateShutdownTask(), CancelShutdown(), StartShutdown(), Perpetuum.Host (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.29
Nodes (13): FakeSession.cs, FakeSession.cs, DeselectCharacter(), HandleLocalRequest(), FakeSession(), Perpetuum.Tests.Fakes.Sessions, ForceQuit(), SignIn() (+5 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, if(), GetMaxRegisteredCount(), GetProbeInfo(), GetRegisteredCharacters(), SendDeviceDead(), OnUnitsFound(), ReloadRegistration() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, MissionIssuer(), FromRecord(), CheckStanding(), ToDictionary(), MissionStandingRequirement(), MissionStandingChange() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, Perpetuum.Services.Relay, Serialize(), PostCurrentServerInfoToWebService(), SaveServerInfoToDb(), if() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences, ToString(), ToDictionary(), OnFlockNpcCreated(), FlockFactory() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Update(), RefreshAsync(), Refresh(), Start(), Stop(), if() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, SetupEffect(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, SetRenewRequired(), RemoveEffect(), CanApplyEffect() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): SentryTurret.cs, UpdateVisibility(), OnUpdate(), Perpetuum.Zones.RemoteControl, UpdateUnitVisibility(), OnAggression(), OnUnitLockStateChanged(), Kill() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithDamages(), IDamageBuilder, WithAllDamageTypes(), Perpetuum.Modules.Weapons, foreach(), DamageInfo(), CalculateDamages() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, MoveToFolder(), ListMails(), DeleteFolder(), DeleteMail(), ListUsedFolders(), SendWelcomeMailExitTutorial(), Perpetuum.Services.Mail (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), using(), HandleRequest(), if(), CheckCombatState() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, ToDictionary(), IsContributing(), OnEnterZone(), Perpetuum.Zones.PBS.ProductionNodes, OnUpdate(), GetDebugInfo(), AcceptVisitor() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), if(), UnstackAmount, HandleRequest(), CheckFieldTerminalRange() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordToDictionary(), Perpetuum.Data, ToInsertString(), valueFactory(), RecordsToDictionary(), GetValue(), default() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendTerrainData(), SendPacket(), SendBeam(), SendBeamIfVisible(), ResetLogoutTimer(), IZoneSession (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, return(), Unit, ToString(), SetFlag(), UnitStates(), if() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Perpetuum.Services.Economy, EconomySnapshotService, Init(), if(), catch(), TakeSnapshot() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, GetNonDiagonalNeighbours(), FloodFill(), GetNearestPoint(), Distance(), DirectionTo(), while(), OffsetInDirection() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), ToString(), return(), Perpetuum.Zones.PBS.Connections, ToDictionary(), GetAsUnit(), DeleteFromDb() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ProductionInProgressRepository(), ResumeProduction(), ToDictionary(), ProductionInProgress(), switch(), GetAllByFacility(), Delete() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, CreateCorporateHangarFolder(), AcceptVisitor(), CorporateHangarFolder, AddItem(), SetLogging(), ReloadItems() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, GetLandMineEids(), Corporation, Create(), Get(), values(), Perpetuum.Groups.Corporations (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibility(), IsInRangeOf3D(), IsVisible(), UpdatePlayerVisibility(), Perpetuum.Units, GetUnitsWithinRange2D(), GetVisibleUnits() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, GetParentModule(), AcceptVisitor(), GetOrLoadParentEntity(), Ammo, ModifyCycleTime(), ModifyOptimalRange() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, CreateSuccessBeam(), CanUseAndCheckError(), AcceptVisitor(), CreateInteractionBeam(), catch(), IsInAlarmSwitchRange(), Use() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, MissionTargetSuccessLogEntry, DrawMissionTargetLog(), FromRecord(), DrawOneCategory(), DrawEllipseOnPoint(), while(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, GetQueueInfoDictionary(), EnqueuePlayer(), foreach(), Factory(), catch(), RemovePlayer(), ProcessQueueAsync() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), GetByName(), Perpetuum.EntityFramework, GetDefinitionsByCategoryFlag(), IEntityDefaultReader, GetAll() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), IN(), IsExcluded(), ToString(), Perpetuum.Services.RiftSystem, GetPosition(), foreach() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AddItem(), AcceptVisitor(), PublicCorporationHangarStorage(), GetParentDockingBase(), if() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponent(), Refinery, RealMaxSlotsPerCharacter(), Refine() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), if(), RelocateItems, HandleRequest(), CheckFieldTerminalRange() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, RemoveMember(), GetGangByMember(), IGangManager, JoinMember(), Perpetuum.Groups.Gangs, DisbandGang() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, InitContainer(), catch(), if(), foreach(), TypedParameter(), Map(), Stop() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, FromRecord(), CollectMyMissions(), foreach(), ToDictionary(), Init(), if() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, IsLocalRadiusClearForBase(), CheckTimer(), foreach(), FindSpawnPosition(), Update(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, SpawnNextWave() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, if(), AddToDictionary(), DockingBaseMapVisibility(), SetNetworkVisibleOnTerritoryMap(), NetworkMapVisibility(), PBSTerritorialVisibilityHelper() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), BuildUpsertThreshold(), Perpetuum.AdminTool.EquipmentSets, RawSqlChange(), BuildRenameSet(), BuildInsertMember() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, SapAttackers(), NotImplementedException(), if(), Perpetuum.Zones.NpcSystem.SapAttackers, HasActivePresence(), GetNextPresence() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Connect(), ClientConnection(), EnqueueCompletionSource(), if(), SendHandshakeAsync(), Send() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, ToString(), ToDebugString(), AppendToPacket(), foreach(), AddToDictionary(), IsRelated(), ToDictionary() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), InfoBuilder(), GetEntityDefaults(), catch() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, Perpetuum.Zones.PlantTools, OnEnterZone(), Kill(), OnUpdate(), IsMedicineLeft(), HealWallsInRadius(), CreateDeployableItem() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, FindNextRoamingPosition(), CompareTo(), CalculateCost(), Distance(), while(), IsRoamingPosition(), ToString() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, PresencesView(), OnShowFlocksClick(), OnSaveClick(), Perpetuum.AdminTool.Views, OnRemoveClick(), InitializeComponent() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, foreach(), FloodFill(), for(), Perpetuum.Collections.Spatial, GetCells(), GetCellCoordIndex() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, LoadIdleNicAsync(), EconomyMoneySupplyRepository(), LoadAllBalancesAsync(), LoadAsync(), while(), LoadTotalNicAsync() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Remove(), if(), IndustrialValueManager, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, GetMostValuableTarget(), Contains() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TwoPointIslandValidator(), LoadAllValidators(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, TargetSelectionValidator(), ITargetSelectionValidator, if() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetExtensionIDsByName(), GetExtensionByID(), GetExtensionByName(), GetExtensionIDByName(), Extension(), GetExtensionsByAggregateField(), Perpetuum.Services.ExtensionService (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetUnitOrThrow(), GetStaticUnits(), GetTeleportColumns(), GetBuildingsDictionaryForCharacter(), UpdateUnitRelations(), IsOverlappingWithCategory(), Perpetuum.Zones (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, UnequipAmmo, HandleRequest(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, if(), CheckFieldTerminalRange() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Update(), VisitBlurTerraformingOperation(), VisitLevelTerraformingOperation(), VisitSingleTileTerraformingOperation(), using(), switch(), Factory() (+4 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Perpetuum.Zones, EnqueueLayerUpdates(), NullZoneSession, CancelLogout(), Stop(), SendBeam() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithVisibility(), WithSource(), WithState(), WithTarget(), WithType(), WithBulletTime(), Build() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, OnStateChanged(), DirectClear(), if(), Clear(), Update(), Perpetuum.StateMachines (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, PerpetuumException(), OnSummonSuccess(), Perpetuum.Zones.PBS, OnRemovedFromZone(), OnEnterZone(), catch(), CheckDefinitionRelatedConditionsOrThrow() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, if(), GetRelatedTemplate(), GetRandomIndustrialNpc(), GetStarterMaster(), GetRelatedTemplateOrDefault(), GetRandomByMissionLevelAndRaceID() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, if(), foreach(), IMineralConfiguration, return(), MineralConfiguration, MineralConfigurationReader (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, Perpetuum, IMessageSender, ICorporationMessageSender, SendToClient(), SendToCharacter(), SendToAll() (+4 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, GetMySitesLog(), IntrusionHelper, DoSiegeCorporationSharePayOutAsync(), foreach(), Perpetuum.Zones.Intrusion, DoSiegeCorporationSharePayOut() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, InitializeComponent(), FindParentEntitiesVm(), OnDeleteEntityClick(), OnDiscardClick(), OnAddStatClick(), while(), Perpetuum.AdminTool.Views (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, RowsAffectedFor(), Perpetuum.Tests.Fakes.Data, Record(), When(), WhenNonQuery(), lock() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, if(), AttachToUnit(), DropLootFromSecondaryDefinitionToZone(), foreach(), HandleMissionEvent(), ProgressCounter(), ToString() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): Module.cs, ParentIsPlayer(), GetPropertyModifier(), BuildModuleInfoPacket(), GetPropertyModifiers(), AcceptVisitor(), ToDictionary(), UpdateProperty() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, TopicChanged(), Perpetuum.Services.Channels, MemberJoin(), MemberLeft(), if(), ChannelLoggerFactory() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, if(), GetUpdatedProperties(), Get(), Add(), GetEnumerator(), OptionalPropertyChangeEventHandler() (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, foreach(), CompositeProcess(), AddProcess(), AnonymousProcess(), Update(), _updater() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Stop(), RemoveProcess(), if(), foreach(), Perpetuum.Threading.Process, RemoveFirstProcess() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), GetInfos(), SplittableLootGenerator(), Perpetuum.Services.Looting, Generate(), GetGenerators() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): SAP.cs, SAPPlayerInfo(), OnTakeOver(), SendSAPPlayerInfoPacketToPlayer(), using(), OnRemove(), ExtendTimerOnce(), if() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, Update(), while(), RemoveEffects(), OnEffectChanged(), EffectHandler(), ContainsToken(), foreach() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), Perpetuum.Services.TechTree, ToDictionary(), Perpetuum.Log, CorporationTechTreeLogger() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Equals(), return(), if(), FromDbDataRecord(), Perpetuum, GetHashCode() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), if(), switch(), foreach(), ConvertFloat(), ConvertIntArray(), ConvertInt() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ResetToDefaultValue(), Multiply(), ArgumentOutOfRangeException(), NormalizeExtensionBonus(), Perpetuum.Items, AppendToPacket(), AddToDictionary() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, EconomySinkRepository(), LoadRawmatLast30Async(), LoadAsync(), LoadActivePlayerCountAsync(), LoadNicOutLast30Async(), LoadInsuranceCoverageAsync() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PlantHarvester(), return(), switch(), PerpetuumException(), HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, if(), MakeRelic(), FindRelicPosition(), GetNextRelicType(), for(), RollNextSpawnTime() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Deploy(), GetTargetPlantType(), foreach(), catch(), CountNonDiagonalPlants(), using(), PerpetuumException() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): CombatAI.cs, BuildPath(), ProcessHostiles(), CombatAI(), if(), UpdateHostiles(), while(), UpdatePrimaryTarget() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): Presence.cs, foreach(), AddFlock(), CreateAndAddFlock(), CreateAndAddFlocks(), Presence(), OnFlockAdded(), if() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, BuildInsertPackage(), BuildDeletePackage(), BuildDeletePackageItem(), RawSqlChange(), BuildInsertPackageWithItems(), Perpetuum.AdminTool.Packages (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, HasMembers(), IsMember(), Insert(), IChannelMemberRepository, GetAllByCharacter(), Update() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): StaleLoginReportingTests.cs, StaleLoginReportingTests.cs, return(), Perpetuum.Tests.Unit, LoadAccount(), private(), An_ordinary_login_reports_no_ghost_at_all(), A_stale_login_still_holding_its_session_is_reported_with_its_silence() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, UpdateCategory(), Initialize(), RemoveComponent(), Perpetuum.AdminTool.NewItem, LoadFromClone(), HasDuplicateIngredients() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ItemsFromDictionary(), BuildComponents(), ItemScoreSum(), CreateFromDictionary(), ToDictionary(), OnValidate(), RobotTemplateFactory() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): RoamingState.cs, RoamingState.cs, FindNextRoamingPosition(), RunTask(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IsAllNotIdle(), RoamingState(), if() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, while(), TryGetMinSlope(), CompareTo(), ToString(), GetHashCode(), foreach(), Perpetuum.Zones.NpcSystem.Presences.PathFinders (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Perpetuum.Accounting, GetBySteamId(), GetAll(), Insert(), GetAccessLevel(), Delete(), AccountRepository (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, GetPricePerSecond(), foreach(), CreateSystemStorage(), GetDockingBase(), CheckFacilitySlots(), if(), InitConnected() (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, GetStandingsList(), GetStandingLogs(), GetReputationFor(), WriteStandingLog(), ReloadStandingForCharacter(), IStandingHandler (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, Perpetuum.Services.Standing, InsertOrUpdate(), GetAll(), Delete(), DeleteNeutralStandings(), GetStandingForCharacter() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, BuildStatChanges(), AddIfChanged(), BuildInsertEntityWithStats(), RawSqlChange(), foreach(), ComputeDeleteChanges() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, CreateZoneRiftConfigFromRecord(), ZoneRiftConfigRepository(), ZoneRiftConfig(), GetMaxLevel(), GetMaxRifts(), Perpetuum.Services.RiftSystem (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, AsyncProcess(), AsTimed(), ToCompositeProcess(), if(), Perpetuum.Threading.Process, TimedProcess() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateMemberRole(), Update(), Insert(), UpdateLeader(), Perpetuum.Groups.Gangs, GetGangIDByMember(), DeleteMember() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, GetHashCode(), Area(), FromXY(), ComputeDistrict(), Perpetuum.Collections.Spatial, while(), ToString() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, SelectById(), GetLevel(), GetEnumerator(), Perpetuum.Services.ExtensionService, if(), foreach() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, if(), GetVisibleUnits(), HunterDrone(), Perpetuum.Zones.RemoteControl, UpdateVisibility(), IsQualifyingTarget() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnAddClick(), FlocksView(), if(), InitializeComponent(), OnSaveClick(), while() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, Update(), UpdateIndustrialTarget(), WriteLog(), ToAggressorAI(), if(), GatheringIndustrialDroneAI() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, CreateActiveEnergyState(), Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), OnEnterZone(), OnUpdate(), GetChargeAmount(), TryCollectCoreConsumption() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TryInvokeStrategy(), TargetPropagatedPrimary(), TargetRandom(), TargetWithinOptimal(), TargetMostHatedOrClosest(), TargetClosest(), CombatTargetSelectionStrategy() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, SetupEffect(), OnAction(), NoxModule(), OnError(), Perpetuum.Modules, if() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, GetOrAddHostile(), Clear(), Contains(), foreach(), Remove(), ToDebugString() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, if(), CancelAllCorporationOrders(), GetMemberRole(), CanTransfer(), CanPayOut(), AddMember(), PerpetuumException() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetMax(), CreateRelicZoneConfigFromRecord(), GetZoneConfig(), RelicZoneConfig(), GetZoneRelicConfiguration(), GetTimeSpan() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, SendModuleStateToPlayer(), ActiveModule(), ModifyValueByOptimalRange(), HandleOffensivePVPCheck(), GetLineOfSight(), if(), IsInRange() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, HighwaySegmentInfo, Factory(), BoundingArea(), GetLiveHighwaySegments(), SubmitMore(), using(), Update() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, UpdateBlobLevel(), UpdateBlob(), Perpetuum.Zones.Blobs, CalculateValue(), BlobHandler(), if() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToAggressorAI(), ShouldStopFleeing(), ToHomeAI(), Update(), WriteLog(), Perpetuum.Zones.NpcSystem.AI, ComputeRetreatDestination() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, Perpetuum.ServerService2, ExecuteAsync(), catch(), if(), StartServer(), while() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, Every_documented_stored_procedure_exists(), DocumentedNames(), Every_documented_function_exists(), while(), RoutineNames(), ProcedureNameFromDocumentedFileName() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): FileSystemExtensions.cs, FileSystemExtensions.cs, CreatePath(), CreateLayerPath(), ReadLayerAsByteArray(), MD5(), MoveLayerFile(), Perpetuum.IO (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): Egg.cs, WaitForSummonersState(), Update(), BeginSummonState(), AddSummoner(), Enter(), OnSummonSuccess(), if() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, IsAnyRole(), GetHighestContainerAccess(), HasAllRoles(), HasRole(), GetRelatedRemoveAccess(), SetRole(), CleanUpHangarAccess() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToDictionary(), Insert(), Perpetuum.Services.MissionEngine.MissionStructures, switch(), Init(), GetIssuerCorporationByCategory(), DeleteFromDb() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), foreach(), OnSubscribe(), Perpetuum.Zones.Beams, if(), Subscribe() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Perpetuum.Zones.Environments, CollectEnvironmentData(), ListEnvironmentDescriptions(), CollectBlockingHeight(), FromDictionary(), SampleEnvironment(), ToPosition() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GetColorBySpotType(), DrawWorstSpotsMap(), if(), foreach(), ArgumentOutOfRangeException() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, ScanItems(), foreach(), Perpetuum.Zones.Scanning.Modules, OnTargetScanned(), if(), ContainerScanner() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), OnEnterZone(), if(), Perpetuum.Zones.Teleporting, OnRemovedFromZone(), GetTeleportDescriptions() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), if(), TierInfo(), Perpetuum.EntityFramework, return(), Equals() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Log(), CombatLogger(), if(), Factory(), Expired(), Update() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, if(), foreach(), CalculateHashCode(), Update(), InsertAndGetIdentity(), Insert() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), OnTestClick(), OnCancelClick(), if(), InitializeComponent() (+3 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, OnUpdate(), Kill(), SetDeconstructionRight(), OnEnterZone(), Perpetuum.Zones.PBS.DockingBases, IsDeconstructAllowed(), AuthorizedCorpOfficers() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Entities, OnPropertyChanged(), OnIsQueuedChanged(), ApplySnapshot(), EntityDefaultSnapshot (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, while(), Flush(), Perpetuum.Log.Loggers, if(), foreach(), FileLogger() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnPropertyChanged(), foreach(), Entity(), OnCompletedTransaction(), OnEnlistTransaction(), if(), OnSaveToDb() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, Dispose(), CreateCommand(), Close(), BeginTransaction(), ChangeDatabase(), Perpetuum.Tests.Fakes.Data (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), AppendByte(), for(), AppendInt(), AppendByteArray(), BinaryStream(), AppendLong() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, in(), if(), GetAll(), CreateTeleportDescriptionFromRecord(), UpdateActive(), Perpetuum.Zones.Teleporting (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, action(), CreateUpdateProfiler(), ExecutionTimeOf(), Perpetuum, if(), for() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, PerpetuumException(), Ice(), CreditActivator(), Activate(), ExtensionPointActivator(), Perpetuum.Services.MarketEngine (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SendAttackAlert(), if(), OnConstructionLevelChanged(), OnOrphanedStateChanged(), ForceDeconstruct(), OnOnlineStatusChanged(), SetToDeconstruct() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Perpetuum.Players, IsUpdateValid(), ProcessQueue(), Stop(), StopAndDispose(), Start(), EnqueueMove() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, Perpetuum.AdminTool.Translations, InvalidOperationException(), Load(), UnusedLanguages(), while(), TryAddLanguage(), TryAddKey() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, if(), BuildIntrusionPacket(), GetRandomModifier(), BuildReinforcePacket() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Get(), DeleteByID(), GetAll(), Insert(), Perpetuum.Items.Templates (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, if(), GetPlantInfoForClient(), for(), GetSpreadingBasedWinnerPlantType(), foreach(), GetWinnerPlantTypeBasedOnFertility() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, SendAffectedPositions(), ProcessAffectedPositions(), AffectedTile(), EnqueueTerraformingOperation(), foreach(), if(), DequeueTerraformingOperations() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, SetRounds(), LoadByProductionId(), IsActive(), if(), return(), ProductionLine(), CreateFromRecord() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ActiveBonuses(), GetBonusWithConditions(), AddBonus(), foreach(), MissionBonusCollector, Perpetuum.Services.MissionEngine.MissionBonusObjects (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, lock(), catch(), CheckTradersAndThrowIfFailed(), if(), HandleRequest(), using() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName, HandleRequest(), Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonObjective, SeasonPackageItem, SeasonTier, SeasonCharacterPoints, Season, SeasonActivityRate (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.20
Nodes (10): Item.cs, GetBasePropertyModifier(), AddPropertiesToDictionary(), CanStackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), foreach(), StackTo(), Unstack() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, catch(), Close(), InitializeComponent(), OnLogoutClick(), OnCommitClick() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Delete(), Get(), GetAll(), Insert(), Perpetuum, Update() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): ServerWideEpBonusStateTests.cs, ServerWideEpBonusStateTests.cs, Activation_adds_duration_to_remaining_time(), Expired_state_is_not_reactivated_or_extended(), ServerWideEpBonusStateTests, Perpetuum.Tests.Unit, for(), Five_plus_five_activations_stack_to_plus_twenty_five_for_one_hundred_twenty_hours() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), DeleteArtifactsByMissionGuid(), GetArtifactLoots(), GetArtifactInfo() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, Traverse(), GetEnablerExtension(), Perpetuum.Services.TechTree, ToString(), ToDictionary(), GetHashCode(), Extension() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Delete(), GetAllByCharacter(), GetAllByDockingBase(), GetAll(), Get(), Perpetuum.Services.Sparks.Teleports, Update() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, SetRadiusOnTeleports(), if(), HandleRequest(), foreach(), for() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, OnPropertyChanged(), IsCategoryMatch(), ObjectiveFilterOption(), ScoringModeOption(), foreach(), BuildMaterialLists(), catch() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Dispose(), ReadLock(), Read(), Perpetuum.Threading, if(), WriteLock() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Perpetuum.Services.Relay, ToDictionary(), RelayInfo, RelayInfoBuilder(), if(), Build() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, LoadAll(), Perpetuum.RequestHandlers, foreach(), if(), HandleRequest(), ToDictionary() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, if(), GetFinishedPeriodicMissions(), AddToFinishedMissions(), FinishedMissionsClearCache() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, SetGang(), RemoveUnit(), Perpetuum.Zones, IZone, AddUnit(), Enter() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, AttachListener(), OnMessageReceived(), foreach(), Log(), Perpetuum.Services.EventServices, while(), Start() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, UserZoneUnitRepository(), Update(), if(), Delete(), GetAll(), foreach() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), MarketCleanUpService(), foreach(), Perpetuum.Services.MarketEngine, Update(), if() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.38
Nodes (10): FakeRelayServices.cs, FakeRelayServices.cs, ConfigOnlyAllowAdmins(), Update(), Perpetuum.Tests.Fakes.Sessions, SendStateToClient(), Start(), FakeRequest() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, InitProperties(), UpdateRelatedProperties(), Perpetuum.Robots, GetPropertyModifier(), CheckCpuForModule(), BuildPropertiesDictionary(), CamouflageUpdate() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, action(), CreateTransaction(), DbQueryFactory(), CreateTransactionAsync(), using(), Query() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RefreshOriginalFromCurrent(), ApplySnapshot(), CreateNew(), OnIsQueuedChanged(), Perpetuum.AdminTool.Templates, OnPropertyChanged() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, InsuranceQuery(), GetFacilityInfo(), GetFeeExtensionBonus(), GetInsuranceDays(), GetTimeExtensionBonus(), GetSlotExtensionBonus(), catch() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): Flock.cs, RemoveMember(), LootGenerator(), OnNpcCreated(), OnAllMembersDead(), Log(), Flock(), CreateMemberInZone() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlantSeedDeployer(), PlaceConcreteOrThrow(), IsWallAmountMatch(), PutPlantOrThrow(), IsWallConditionsMatch(), IsPositionValidForPlantingOrThrow(), if() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, UnpackItems, using(), HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), PackItems, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnUpdate(), ToString(), ResetDynamicDespawnTimer(), OnSpawned(), OnFlockAllMembersDead() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, RemoveRow(), HasDuplicates(), Perpetuum.AdminTool.NewRobot, LoadFromClone(), Initialize(), foreach() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, CheckLoadableAmmo(), AddChild(), ClearChildren(), ConsumeAmmo(), InitAmmo(), VisitAmmo(), GetAmmo() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, IsHostileCorporation(), ActiveCoreState(), EnergyStateFactory(), Enter(), IsHostile(), if(), WarmUpCoreState() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, Perpetuum.Zones, ZoneExtensions, DrawEnvironmentForDecor(), DrawEnvironmentByUnit(), DrawEnvironmentByDefinitionAndPosition(), BlockingInfo(), DrawBlockingByDefinition() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ExtractWithinRange(), SetOnlineStatus(), OnLoadFromDb(), OnUpdateToDb(), PBSActiveObjectAction(), OnInsertToDb(), Perpetuum.Zones.PBS.EnergyWell (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.20
Nodes (10): Layer.cs, fixed(), CopyFromStreamToArea(), CopyAreaToByteArray(), if(), SetArea(), GetValue(), SetValue() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, OnSpawning(), ExpireWave(), GetActiveReinforcments(), CheckState(), FindSpawnPosition(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, ClearVolunteer(), GetExpiredVolunteers(), AddVolunteer(), Perpetuum.Groups.Corporations, IVolunteerCEOService, TakeOverCeoRole() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackCollateral(), DeleteFromDb(), GetLocalPublicContainer(), if(), TransportAssignment(), ReturnToLocalPublicContainer(), PaybackReward() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, Encrypt(), CreateAndEncryptFor(), ZoneTicket(), Perpetuum.Zones, TryDecrypt(), GetCharacterFromEncryptedTicket() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), AcceptVisitor(), AddProperty(), if(), UpdateProperty() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, HandleRequest(), SendAllPresetsToCharacter(), if(), Sender(), Perpetuum.RequestHandlers.FittingPreset, CorporationFittingPresetRepository() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): RemoteControlledCreature.cs, SetBandwidthUsage(), RemoveFromZone(), Scoop(), RemoteChannelDeactivated(), Perpetuum.Zones.RemoteControl, OnUpdate(), IsHostilePlayer() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, using(), SocialConfirmPendingFriendRequest, if(), HandleRequest(), CreateMessageToClient(), PerpetuumException() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, for(), Decrypt(), Encrypt(), Crypt(), Perpetuum, Rc4() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, LoadFromClone(), foreach(), if(), Initialize(), HasDuplicateConfigColumns(), AddConfigRow() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, if(), SubtractFromWallet(), walletFactory(), TransferCredit(), GetWallet(), Perpetuum.Accounting.Characters (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, switch(), if(), IsPublic(), Perpetuum, return(), GetFormula() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamBuilder(), Beam(), if(), NewBuilder(), Perpetuum.Zones.Beams, Dispose() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, GetRunningMissionsSql(), CreateFromProgressUpdate(), foreach(), CreateFromRecord(), SetCurrentTargetOrder(), ToString(), LoadZoneTargets() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Point(), foreach(), for(), if(), GetNeighbours(), Vector2(), ToPosition() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), OnReceived(), while(), TcpConnection(), OnHandleSocketException(), Disconnect(), catch() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, Perpetuum.Modules.EffectModules, OnError(), SetupEffect(), OnApplyingEffect(), RemoteSensorBoosterModule(), CanApplyEffect() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, foreach(), catch(), using(), Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), SetTurretType(), Save() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, if(), GetOrLoadRobotForCharacter(), GetRobot(), LoadRobot(), LoadRobotOrThrow(), RobotHelper() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest(), MarketModifyOrder(), catch(), if() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository(), if(), LoadAllAsync(), Perpetuum.AdminTool.Templates, ToLong(), while() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, while(), OnShowAllCategoriesClick(), OnReloadClick(), Perpetuum.AdminTool.Views, OnCategoryTreeSelectedItemChanged(), OnNewEntityClick(), OnApplyCategoryClick() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickCategoryMain_Click(), PickPrototypeCategory_Click(), PickAttributeMain_Click(), InitializeComponent(), Perpetuum.AdminTool.Views, OnPreviewKeyDown(), NewItemDialog() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, Perpetuum.Zones.Eggs, foreach(), OnSummonSuccess(), Initialize(), IsHostileFor(), if() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, foreach(), Describe(), Bit(), AttributeFlagsCatalog(), Perpetuum.AdminTool.Entities, IsSet() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ZoneConfigurationReader(), GetStorage(), Perpetuum.Zones, IZoneConfigurationReader, GetAll(), foreach() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), GetBalance(), if(), AccountWallet(), PerpetuumException(), SetBalance() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, DbConnectionFactory(), CommandText(), ExecuteSingleRow(), Timeout(), using(), return(), Perpetuum.Data (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, Perpetuum.AdminTool.NewItem, AddAggModRow(), LoadFromClone(), Initialize(), foreach(), AddModPropertyRow() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetProductionPriceModifier(), GetItemReserchLevelByCalibrationProgram(), GetProductionDuration(), GetOriginalDefinitionFromPrototype(), GetResultingDefinitionFromCalibrationDefinition(), IsItemResearchable(), GetPrototypePair() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, foreach(), AddRelicToZone(), DoGetRelicListDictionary(), UpdateRelics(), while(), using(), SpawnRelic() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnAddThresholdClick(), EquipmentSetsView(), OnAddMemberClick(), if(), InitializeComponent(), OnReloadClick() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, OnError(), AddProperty(), OnAction(), GetDamageBuilder(), ModifyValueByReactorRadiation(), foreach(), Perpetuum.Modules (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoForArtifact(), foreach(), GenerateFakeInfoByChoosenPosition(), MissionTargetSuccessInfoGenerator(), PickClosestTerminalForProduction(), PickClosestMissionLocation(), GenerateFakeInfoWithSearchOriginAndRandom() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), GetNodes(), QuadTreeNode(), TryAdd(), if(), Perpetuum.Collections.Spatial (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, if(), foreach(), Load(), Perpetuum.Bootstrapper.Modules, WeatherEventListener(), WeatherService() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, GetTargets(), CorporationEffect, OnTick(), SetupEffect(), SetCorporationEid(), Perpetuum.Zones.Effects (+2 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, Perpetuum.Zones.NpcSystem.SapAttackers, DeactivatePresence(), IsActivePresence(), SapAttackerPresence(), SetActivePresence(), ToString() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Visit(), Perpetuum.Items, CheckExtensions(), Check(), if(), CheckItemEnablerExtensions() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, DeactivatePresence(), IsActivePresence(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementWave(), SetActivePresence(), ToString() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, if(), Enter(), IdleAI(), ToHomeAI(), Update(), ToAggressorAI() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, WriteLog(), TryGetNode(), foreach(), if(), GenerateNewNode(), GetNodesByArea(), RunAction() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, GetEntry(), Buy(), foreach(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), Perpetuum.Services.ItemShop, ItemShopEntry() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, CreateFromRecord(), RedeemDone(), GoodiePackHandler(), if(), Redeem(), foreach(), RedeemableItemInfo() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), RefreshAsync(), EconomySinkEffectivenessViewModel(), CanRefresh(), catch() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrdersAsync(), ConsolidateStatisticsAsync(), ConsolidateStatistics(), Perpetuum.Services.MarketEngine, MarketAutoOrdersManager, Stop(), Start() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, ToString(), Perpetuum.Services.MissionEngine.Missions, CheckConsistency(), LoadIssuer(), CoinQuantity(), foreach(), IsExistingIndex() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnCancelClick(), OnOkClick(), if(), Perpetuum.AdminTool.Views, InitializeComponent(), OnDoubleClick() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, if(), NpcChatEcho(), DirectMessenger(), HandleMessage(), ChatEcho(), using() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), SeasonSnapshot, CreateNew(), if(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, if(), CreateItemRequestHandler(), HandleRequest(), GetTargetContainer(), CreateItem(), using() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, if(), Perpetuum.Services.TechTree, values(), WriteLog(), GetLogEventRecords(), GetAll() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnBalanceUpdating(), OnCommited(), Perpetuum.Accounting.Characters, SetBalance(), GetBalance(), CharacterWallet() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), GetProperties(), OnAction(), if(), Perpetuum.Modules.EffectModules, EccmModule() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): Mission.cs, GenerateMissionFromRecord(), ArgumentOutOfRangeException(), switch(), InitIssuer(), LoadIssuer(), Mission(), if() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, ToHunterApproachAI(), ToHunterRetreatAI(), Update(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, if(), Enter() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): LandMine.cs, Perpetuum.Zones.LandMines, OnUpdate(), OnUnitsFound(), GetNoticedUnits(), AcceptVisitor(), LandMine, IsInRangeOf3D() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), if(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, BuildInsert(), foreach() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, Perpetuum.AdminTool.NewItem, Initialize(), RemoveRow(), LoadFromClone(), foreach(), AddRow() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Remove(), Get(), GetAll(), GetAllByAccount(), Perpetuum.Accounting.Characters, NotImplementedException() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Perpetuum.Threading.Process, while(), Stop(), Update(), AsyncProcess(), if() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, Perpetuum.Items.Ammos, ModifyDroneArmorMax(), ModifyDroneMiningAmount(), ModifyDroneDamage(), AcceptVisitor(), ModifyDroneHarvestingAmount(), Initialize() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, foreach(), ActiveEnergyState(), EnergyStateFactory(), Enter(), PBSHighwayNode(), RefreshAll(), WarmUpEnergyState() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, foreach(), GetEffectDefaultModifiersDictionary(), GetEffectDefaultModifiers(), EffectHelper(), Perpetuum.Zones.Effects, GetEffectInfosDictionary() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned, using(), foreach(), catch(), Perpetuum.RequestHandlers.Zone, HandleRequest() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, CreateRobotTemplateRelationFromRecord(), Init(), GetAll(), RobotTemplateRelations(), Get(), Perpetuum.Items.Templates (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, switch(), EffectiveAmount(), Perpetuum.Services.ProductionEngine, ProductionComponent(), IsSkipped(), ProductionLiveComponent (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Visit(), foreach(), if(), OnMineralScanned(), RandomizeDirection(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, AcceptVisitor(), PBSActiveObjectAction(), ToDictionary(), if(), Perpetuum.Zones.PBS.CoreTransmitters, PBSCoreTransmitter() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, LookupCache, foreach(), RefreshEntitiesAsync(), RefreshTemplatesAsync(), while(), Perpetuum.AdminTool.Common (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, return(), ToGenxyString(), Remove(), Set(), Contains(), Clear(), Perpetuum.EntityFramework (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, SetValue(), NullProperty(), OnPropertyChanged(), if(), OnPropertyChanging(), OnAfterPropertyChanging(), CalculateValue() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), GetApplications(), Perpetuum.Groups.Corporations.Applications, GetCorporationApplications(), DeleteAll(), GetApplicationsByCharacter() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetExtensions(), GetAllSchoolExtensions(), Perpetuum.Services.ExtensionService, GetAllSparkExtensions(), GetRobotComponentExtensionBonus(), GetAllCorporationExtensions(), foreach() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetIndustrialCorpByAlliance(), GetAllianceEidByRace(), GetAllDefaultCorporationEid(), LoadAllianceInfo(), if(), IsCorporationDefault(), GetAllianceEidByPostFix() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnUpdate(), OnEnterZone(), foreach(), ApplyEffect(), CheckDeploymentAndThrow() (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, foreach(), Create(), PerpetuumException(), SetData(), Perpetuum, ToString() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Perpetuum.Tests.Integration.Content, FROM(), ContentInvariantTests, foreach(), Every_documented_content_invariant_holds(), Invariant() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, BuildInsert(), BuildDelete(), ComputeBulkChanges(), RawSqlChange(), if(), Perpetuum.AdminTool.Editing (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), SeasonsViewModel(), OnShowPackagesChanged(), BackToList(), OnIsInDetailChanged(), if(), foreach() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, RawSqlChange(), BuildInsert(), ComputeBulkChanges(), if(), Perpetuum.AdminTool.Editing, foreach() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, CanRefreshNow(), AutoMarketViewModel(), OnIsRefreshingChanged(), Perpetuum.AdminTool.ViewModels, RefreshNow(), catch() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, foreach(), BuildScanOneTileResultPacket(), Perpetuum.Zones.Scanning.Scanners, Visit(), using(), if() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), NonPersistentArtifactInfo(), ArtifactInfo(), GenerateArtifactInfo(), if(), DynamicArtifactInfo() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSPrototyperEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSMillEnablerNode, PBSResearchLabEnablerNode, PBSReprocessEnablerNode, Perpetuum.Zones.PBS.ProductionNodes, PBSRepairEnablerNode (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), return(), AcceptVisitor(), Prepare(), if(), DoTerraform(), FillBufferWithCurrentAltitude() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, Get(), if(), IntrusionSiteInfo(), Perpetuum.Zones.Intrusion, SaveToDb(), ToDictionary() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnReloadClick(), SeasonsView(), RequestBack(), OnLoaded(), Perpetuum.AdminTool.Views, if() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, InsertMember(), UpdateMemberRole(), UpdateLeader(), IGangRepository, Perpetuum.Groups.Gangs, DeleteMember() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, Perpetuum.Modules.Weapons, switch(), UpdateProperty(), CheckAccuracy(), ApplyEffectModifiers(), AcceptVisitor(), CalculateValue() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), PublicContainer, GetOrThrow(), CreateWithRandomEID(), AcceptVisitor(), Perpetuum.Containers (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetTransactionType(), SetInvolvedCharacter(), SetCreditChange(), TransactionLogEventBuilder, Perpetuum.Common.Loggers.Transaction, Build(), SetCreditBalance() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, if(), Perpetuum.Zones.CombatLogs, HandleCombatEvent(), ToDictionary(), switch(), Factory() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, FromDictionary(), ToDictionary(), GetHashCode(), IsEmpty(), string(), Perpetuum.GenXY, FromObject() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, CreateLoots(), ArtifactScanner(), if(), foreach(), SpawnNpcs() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, AddStandingInfoToDictonary(), PBSStandingController(), Perpetuum.Zones.PBS, IHaveStandingLimit, if(), IStandingController (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, CheckExtensionLevelAndThrowIfFailed(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, if(), SparkTeleportUse(), using() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, QueueSave(), LoadAsync(), AutoMarketConfigViewModel(), if(), foreach() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), CreatePassableBitmap(), SaveBitmap(), Perpetuum.Zones, CreateBitmap(), if() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), HandleRequest(), if(), MarketAddCategory(), Perpetuum.RequestHandlers.Markets, foreach() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialInfo(), RareMaterialHandler(), GenerateRareMaterials(), Perpetuum.Zones.Terrains.Materials, if(), CreateFromDbDataRecord() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, UpdateMovement(), foreach(), PruneInactiveHostiles(), CoveringAI(), BuildPath(), if(), WriteLog() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, StandingsHolder(), SetStanding(), StandingHandler(), if(), GetOrAddStandingHolder(), foreach(), SendStandingDataChangedToHosts() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnEnterZone(), GetTargetUnits(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), foreach(), CheckDeploymentAndThrow() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, ToString(), GetTargets(), OnRemoved(), Perpetuum.Zones.Effects, OnTick(), foreach(), AuraEffect (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Perpetuum.Services.Relay, foreach(), catch(), EnqueueAccount(), Start(), Update(), Stop() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, WriteSessionToSql(), Perpetuum.Services.ProductionEngine, Factory(), AddMember(), GetQueryDictionary(), foreach() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, GetHashCode(), EffectToken(), Equals(), NewToken(), Perpetuum.Zones.Effects, ToString() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Perpetuum.Players, if(), NpcDeathLogEvent, GetHistory(), WriteLogEventToDb(), PlayerDeathLogger() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, if(), CreateInteractionBeam(), MissionStructure(), CreateSuccessBeam() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, Use(), SimpleSwitch, if(), CreateSuccessBeam(), CanUseAndCheckError() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, OnRowChanged(), AddStat(), EnqueueDelete(), Discard(), EntityDetailViewModel(), RemoveSelectedStat(), Save() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), Perpetuum.Robots.Fitting, CreateFrom(), FittingPreset(), if(), ModuleInfo() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, GetFlockOrThrow(), foreach(), MembersCount(), GetFlock(), GetMembers() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, foreach(), DecayChanceProperty(), if(), PowerGridProperty(), SimulateFitting(), CalculateValue(), AddProperty() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, return(), ClearAllConcrete(), HasFlags(), Perpetuum.Zones.Terrains, Equals(), TerrainControlInfo (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, if(), ToDictionary(), return(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), ToScanResult() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), SetTerrafomProtectionCircle(), Perpetuum.Zones.Terrains, foreach(), CreateGarden(), ClearPlantsCircle(), action() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, Perpetuum.Services.EventServices.EventProcessors, NotImplementedException(), OnNext(), OnError(), OnCompleted(), IEventProcessor (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): Gate.cs, if(), OpenOrClose(), using(), HasAccess(), UseGateWithCharacter(), for(), DeleteAndCleanUp() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, AppendEntityInsert(), FormatConfigValue(), if(), RawSqlChange(), foreach(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, RemoteArmorRepairModule(), OnRepair(), OnAction(), AcceptVisitor(), if() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, foreach(), ContainerMover, ContainerFinder(), Perpetuum.RequestHandlers, using(), HandleRequest() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, if(), IntervalTimer(), IsPassed(), action(), Reset(), Perpetuum.Timers (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBanAll(), IChannelBanRepository, UnBan(), Perpetuum.Services.Channels, IsBanned(), GetBannedCharacters() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBan(), Perpetuum.Services.Channels, IsBanned(), UnBanAll(), Ban(), ChannelBanRepository (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, HandleRequest(), catch(), foreach(), Perpetuum.RequestHandlers.Zone.PBS, using(), if() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCorporation(), MessageBuilder(), ToCharacters(), SetupMessageSender(), SetCommand(), SetData(), WithError() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, ResearchKit(), if(), GetResearchLevelByDefinition(), IsMatchingWithItem(), GetResearchLevel(), GetCalibrationDefaults() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, ToSha1(), AuthOutcome, AuthenticateAsync(), Authenticator(), catch(), if() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, foreach(), AdministerDelivery(), catch(), TransportAssignment(), PrepareDeliverOneAssignment(), using(), SendCommandWithTransportAssignmentsAndContainer() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Save(), CreateReportData(), if(), Perpetuum.Zones.CombatLogs, CombatLogSaver(), foreach() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): EntitiesModule.cs, EntitiesModule.cs, Load(), foreach(), InitItems(), if(), EntitiesModule, Perpetuum.Bootstrapper.Modules (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnActivityTypeChanged(), if(), GetEffectiveRateLabel(), OnPropertyChanged(), OnUnitScaleChanged(), OnPointsPerUnitChanged() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), Perpetuum.Services.Social, GetFriends(), GetFriendSocialState(), ICharacterSocial, SetFriendSocialState() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, SendReplyCommand(), Perpetuum.Zones, GetQueueInfoDictionary(), IZoneEnterQueueService, LoadPlayerAndSendReply(), EnqueuePlayer() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, if(), BuildInsert(), BuildDelete(), foreach(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, Load(), foreach(), ArgumentOutOfRangeException(), if(), TerrainsModule, switch() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, GenerateLoot(), HasValidLoots(), Perpetuum.Services.Relics, IRelicLoot, GetRelicLoots(), CreateRelicLootFromRecord() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdatePlayerVisibility(), switch(), UpdateUnitVisibility(), OnUnitVisibilityUpdated(), OnUnitLockStateChanged(), OnUnitEffectChanged(), SelectOptimalLockTargetFor() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.22
Nodes (9): Lock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), Lock(), LockEventHandler(), Cancel(), switch(), Update() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategory(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsConfigMissionAvailable(), IsCollectorAvailable(), Perpetuum.Services.MissionEngine, IsRandomMissionAvailable() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Delete(), ChannelRepository(), Channel(), Perpetuum.Services.Channels, Update(), GetAll() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, EnsureLock(), BuildPath(), while(), if(), foreach(), UpdateMovement(), SupportAI() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, Perpetuum.Services.Trading, AddTrade(), if(), GetTrade(), lock(), ClearTrade() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), VisitMobileWorldTeleport(), GetTeleportDescription(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, VisitMobileStrongholdTeleport() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, ReverseTensionedEaseInEaseOut(), TensionedEaseInEaseOut(), Vector2(), Perpetuum, DistanceFalloff(), DirectionToVector(), DirectionTo() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Stop(), Update(), Start(), Perpetuum.Services.Relics, IRelicManager, GetRelicListDictionary() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, ClearMembersFromSql(), PBSRegGetEidsByRegisteredCharacter(), WriteRegistersToDb(), Perpetuum.Zones.ProximityProbes, GetRegisteredMembers(), DeleteRegisteredMembers() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, ZoneSmooth, Perpetuum.RequestHandlers.Zone, if(), foreach(), HandleRequest(), CalculateBufferOffset() (+1 more)

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToItem(), ToDictionary(), MineralScanResult(), Perpetuum.Zones.Scanning.Results, ToString(), ToPacket()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), NpcsModule, Perpetuum.Bootstrapper.Modules, if(), Load(), return()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, FlushCache(), GetAnyInfoDictionary(), Perpetuum.Groups.Corporations, LoadCorporateInfo(), ToDictionary(), RemoveFromCache(), Get()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, Perpetuum.Zones.Terrains.Materials.Plants, while(), if(), GetNextState(), PlantPhase, IsBlocking(), ToDictionary()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, CorporationLogger(), GetHistory(), Perpetuum.Groups.Corporations.Loggers, Factory(), WriteLogEventToDb(), SetMemberRole()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, RampSample, Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), MixValues(), ZoneDrawRamp, using()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), PerpetuumException(), GangDelete(), HandleRequest(), Perpetuum.RequestHandlers.Gangs, if()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, UnitLock(), Perpetuum.Zones.Locking.Locks, Equals(), AcceptVisitor(), if(), ToString()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, OnUpdate(), AppendTopScoresToPacket(), IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), GetPlayersInSAPRange(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), Sender(), if(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), AddSafeSpawnPoint()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, GetHistory(), Format(), Log(), LogEventFormatter(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Update(), SentryTurretCombatAI(), InitSelector(), Perpetuum.Zones.NpcSystem.AI, if(), TryPriorityStrategy()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository(), Add(), Delete(), GetAll(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged(), CollectCoreConsumption(), foreach(), OnApplyEffect(), GetTargetUnits(), PBSEffectEmitter

### Community 749 - "Entity (Community 749)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, MineralScanResultMove, foreach(), if(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), MarketBuyItem(), HandleRequest(), ActivityEvent(), if(), Perpetuum.RequestHandlers.Markets

### Community 741 - "Entity (Community 741)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, AutoMarketTradeListViewModel(), catch(), LoadAsync(), AddItem(), QueueSave(), Perpetuum.AdminTool.ViewModels, Remove()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), Perpetuum.AdminTool.ViewModels, OpenSettings(), LoginViewModel(), Cancel(), LoginAsync()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetValue(), Perpetuum.Zones.Terrains, ILayer, GetValue(), GetArea(), SetArea()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, if(), KioskSubmitItem, Perpetuum.RequestHandlers.Zone, HandleRequest(), using(), PerpetuumException()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, PlantRuleLoader(), LoadRuleByName(), LoadPlantRulesWithOverrides(), if(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, IRoamingPresence, OnUpdate(), OnSpawned(), Log()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, RecalculateAsync(), Perpetuum.AdminTool.Economy, LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository(), while()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateFromRecord(), CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), NpcReinforcementsRepository

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), EquipmentSetBonusCalculator(), EquipmentSetBonusResult(), Compute(), foreach(), Perpetuum.Robots.EquipmentSets

### Community 656 - "Entity (Community 656)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, GetFriends(), GetFriendSocialState(), SetFriendSocialState(), RemoveFriend(), Perpetuum.Services.Social, foreach(), ToDictionary()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), SendEndProgressBar(), Perpetuum.Players.ExtensionMethods, foreach(), SendPacket(), ToCharacters()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), OnAction(), AcceptVisitor(), if(), DoHarvesting(), Perpetuum.Modules

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Send(), Perpetuum.Network, Disconnect(), ITcpConnection, Receive(), TcpConnectionEventHandler()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), ListenerHelper(), AcceptSocketCallback(), if(), catch(), Perpetuum.Network

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), TargetRichestTile(), TargetRandomTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetPoorestTile(), IndustrialTargetSelectionStrategy(), GetStrategy()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithDuration(), foreach(), Build(), if(), EffectBuilder(), WithOwner()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, PerpetuumException(), GetSolvableRandomMissionsAtLocation(), if(), MissionLocation(), GetRaceSpecificCoinDefinition(), UpdatePositionById(), Visit()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, using(), OnPeriodOver(), AcceptVisitor(), CreateInteractionBeam(), CreateSuccessBeam(), catch(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToString(), ChannelMember(), Perpetuum.Services.Channels, ToDictionary(), HasRole(), WithRole()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), CollectTargetsFromAllGangMembers(), MissionHandler(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), if(), foreach()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Perpetuum.Zones.Scanning.Scanners, CreateArtifactScanner(), foreach(), BuildScanArtifactResultPacket(), Visit(), using()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, if(), Empty(), foreach(), ArgumentException(), FromRows(), Perpetuum.Tests.Fakes.Data

### Community 687 - "Entity (Community 687)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, RemoveProcess(), Stop(), Start(), UpdateLoop(), Perpetuum.Threading.Process, AddProcess(), while()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, NodeUnlocked(), GetInfo(), AddInfoToDictionary(), GetUnlockedNodes(), TechTreeService(), Perpetuum.Services.TechTree

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): IServerWideEpBonusRepository.cs, IServerWideEpBonusRepository.cs, Save(), IServerWideEpBonusRepository, GetForUpdate(), ClearExpired(), Get(), Perpetuum.Services.EventServices

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, MarketRobotPriceWriter(), foreach(), if(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, Update()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Perpetuum.Services.ExtensionService, Clear(), if(), Get(), CharacterExtensions(), Remove()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, Update(), SetBonusEffectApplicator, Perpetuum.Robots.EquipmentSets, ApplySetEffect(), foreach(), if()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, Perpetuum.AdminTool.Packages, BuildFilteredList(), MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), while(), return()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), SendReplyCommand(), if(), OnQueueChanged(), lock(), LoadPlayerAndSendReply(), while()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, if(), AcceptVisitor(), DoExtractMinerals(), RemoteControlledDrillerModule(), OnAction(), Perpetuum.Modules

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): SessionDiagnosticsTests.cs, SessionDiagnosticsTests.cs, SessionDiagnosticsTests, A_closing_session_is_reported_with_everything_needed_to_stitch_the_other_lines(), A_stale_login_that_still_holds_a_session_reports_how_long_it_has_been_silent(), A_census_reports_the_flags_that_have_nobody_connected_behind_them(), A_stale_login_with_no_session_left_is_reported_as_a_flag_nobody_cleared(), Perpetuum.Tests.Unit

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, if(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection(), SimpleTileTerraformingOperation(), return()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, TimeTracker(), Extend(), Perpetuum.Timers, Reset(), Update(), ToString()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, switch(), Perpetuum.Units.ItemProperties, IsRelated(), CalculateValue(), if(), SpeedMaxProperty()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), Perpetuum.AdminTool.NewItem, AddTechTreeRow(), Initialize(), AddEnablerExtension(), LoadFromClone(), AddResearchCost()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Perpetuum.Common, ICentralBank, Update(), SubAmount(), AddAmount(), CentralBank

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, DockAll(), catch(), using(), Perpetuum.RequestHandlers, HandleRequest(), foreach()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Convert(), CategoryFlagsDescriptionConverter, ConvertBack(), AttributeFlagsDescriptionConverter, if(), Perpetuum.AdminTool.Common

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Perpetuum.Bootstrapper.Modules, CommandsModule, Load(), GetCommands(), foreach(), typeof()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, while(), RobotTemplateRelationsView(), OnAddClick(), InitializeComponent(), OnSaveClick(), OnReloadClick(), Perpetuum.AdminTool.Views

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, MineralScanResultDelete, HandleRequest(), foreach(), if(), using(), Perpetuum.RequestHandlers

### Community 824 - "Entity (Community 824)"
Cohesion: 0.25
Nodes (8): ZoneExtensions.Beam.cs, SendBeamsToPlayer(), foreach(), builderAction(), CreateSingleBeamToPositions(), for(), CreateAlignedDebugBeam(), Perpetuum.Zones

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Perpetuum.RequestHandlers, CheckUndockConditionsAndThrowIfFailed(), HandleRequest(), if(), Undock, PerpetuumException()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, catch(), foreach(), Update(), Perpetuum.Accounting, Start(), Stop(), using()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, PerpetuumException(), CorporationRentHangar(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), using()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), OnCategoryFilterChanged(), OnIsLoadingChanged(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, catch(), AutoMarketOrdersViewModel()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, OnCommited(), CorporationWallet(), GetBalance(), OnBalanceUpdating(), SetBalance()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), if(), catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, LimitedCapacityContainer, AddItem(), GetMaximalQuantity(), CheckCapacityAndThrowIfFailed(), AcceptVisitor(), PerpetuumException(), Perpetuum.Containers

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, return(), InfiniteBoxContainer, Create(), if(), AcceptVisitor(), Perpetuum.Containers

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), using(), ZonePutPlant

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, var(), Perpetuum.AdminTool.Export, return(), ParsePartIds(), ExportAsync(), PartRef(), while()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), HandleRequest(), if(), GangSetLeader(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), Perpetuum.AdminTool.NewItem, BasicPanelViewModel(), OnDefinitionNameChanged(), LoadFromClone(), OnCategoryFlagsChanged(), SuggestDescriptionToken()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, Perpetuum.Zones.Terrains, CalculateSlope(), OnAltitudeAreaUpdated(), if(), OnAltitudeUpdated(), SetValue(), return()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), foreach(), BlurTerraformingOperation(), if(), ProduceDirection()

### Community 777 - "Entity (Community 777)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, LootItem(), AppendToPacket(), ToString(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, Trashcan, Get(), IsItemTrashed(), MoveToTrash(), Perpetuum.Containers.SystemContainers, return()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, OnCancelClick(), AddSetMemberWindow(), OnAddClick(), if(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnCancelClick(), AddLanguageWindow(), if(), OnAddClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, foreach(), Perpetuum.AdminTool.ViewModels, if(), AddAutoMarketItemViewModel(), MatchesFilter(), OnFilterTextChanged()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseGrowthState(), GrowthState(), GrowSpawnState(), for(), if(), OnSpawned(), NPCBaseSpawnState()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), HasArtifacts(), GetNextArtifactType(), foreach(), FindArtifactPosition(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 844 - "Entity (Community 844)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Get(), CachedReadOnlyRepository(), Remove(), Perpetuum, GetAll(), NotImplementedException()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), RobotTemplateRelationRow(), Perpetuum.AdminTool.Templates, CreateNew(), ApplySnapshot()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests, ToBool_is_true_only_above_zero(), Perpetuum.Tests.Unit, Clamp_int_bounds_the_value(), Min_returns_the_lower_of_the_two(), Max_returns_the_higher_of_the_two()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetEnablerExtensions(), GetCharacterDefaultExtensions(), GetExtensions(), GetRobotComponentExtensionBonus(), Perpetuum.Services.ExtensionService, IExtensionReader

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), Stop(), SessionCountWriter(), Start(), Perpetuum.Services.Sessions

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, AcceptVisitor(), PickRandomItem(), if(), Perpetuum.Items, LotteryItem(), WeightInfo()

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ToDictionary(), Equals(), Perpetuum.Services.ExtensionService, if(), ExtensionBonus(), GetHashCode()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AddProperty(), if(), AcceptVisitor(), Perpetuum.Modules.EffectModules, SetupEffect(), TargetBlinderModule()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayReward(), Log(), MissionTargetRewardCalculator(), PayAsArtifact(), PayAsMineral(), if(), PayQuantityAndReward()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, TimeKeeper(), Start(), SetStart(), Reset(), Perpetuum.Timers, Update()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GetDayState(), FromCurrentTime(), FromTime(), GameTimeInfo(), Perpetuum.Services.Daytime, if()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, SendQueueInfoToWaitingClients(), DequeueAccountInfo(), lock(), LoginQueueService(), if(), SignInInfo(), while()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.25
Nodes (8): PathFindService.cs, Start(), EnqueuePathFinding(), Perpetuum.Services.PathFind, ProcessPathFindingQueue(), for(), Update(), Stop()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, Find(), while(), if(), FindPositionWithinIsland(), RandomPassablePositionFinder()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, MissionLogList, GetMissionLog(), if(), HandleRequest(), RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions

### Community 630 - "Entity (Community 630)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), default(), for(), IsNullOrEmpty(), Perpetuum, action(), while()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), InsurancePayOut(), InsuranceDescription, if(), ToString(), Perpetuum.Services.Insurance

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, ModifyValueByReactorRadiation(), EnergyDispersionEventArgs(), AddProperty(), if(), EnergyDispersionModule(), Perpetuum.Modules

### Community 637 - "Entity (Community 637)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, TargetPainterModule(), SetupEffect(), AddProperty(), if(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): Effect.cs, Perpetuum.Zones.Effects, EffectFactory(), OnTick(), EffectEventHandler(), AppendToStream(), ApplyTo(), Update()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, if(), AddKeys(), Factory(), EnqueueProgressInfo(), DeliveryHelper(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, AddProperty(), AcceptVisitor(), MineDetectorModule(), if(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), Perpetuum.Units, GetLineOfSight(), ExpiringLosHolder(), if(), ResetLineOfSight()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, ResetMyDictionary(), CheckTargetConsistency(), PerpetuumException(), if(), Log(), switch(), SetTargetPosition_ConfigTarget()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, PerpetuumException(), CorporationVoteCast, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, Stop(), OnSessionAdded(), Add(), GetByAccount(), GetByCharacter(), if(), SessionManager()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, if(), GetAll(), CreateRobotTemplateFromRecord(), Get(), RobotTemplateReader, Perpetuum.Items.Templates

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), SetTargetDefinition(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetComponentsFromRunningTargets(), ToDictionary()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckFieldTerminalRange(), HandleRequest(), using(), StackItems

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterApproachAI(), HunterDroneAI(), ToHunterRetreatAI(), ToHunterSelfDestructAI()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, OnFilterTextChanged(), if(), AddSetThresholdViewModel(), foreach(), MatchesFilter(), Perpetuum.AdminTool.ViewModels

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), catch(), OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), foreach(), RefreshAsync()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), BitItem(), AttributeFlagsPickerViewModel(), ComposeValue(), if()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), OnAddClick(), OnCancelClick(), foreach(), AddFlockRowWindow(), Perpetuum.AdminTool.Views

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, HasActivePresence(), GetNextPresence(), GetActivePresence(), GetAllActivePresences(), INpcPresences

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, SystemContainer(), Perpetuum.Containers.SystemContainers, GetByName(), AcceptVisitor(), if(), return()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, Perpetuum.RequestHandlers.TechTree, foreach(), if(), HandleRequest(), using(), TechTreeDonate()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, TotalIn(), catch(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), CanRefresh(), var()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, VisitTeleport(), switch(), TeleportUse(), TeleportPlayerValidator(), VisitMobileTeleport(), ValidatePlayer(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetAll(), CreatePresenceConfigurationFromRecord(), Get(), if(), PresenceConfigurationReader

### Community 801 - "Entity (Community 801)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Update(), Insert(), PerpetuumException(), LoadAllConfig(), foreach(), Get(), Perpetuum.Zones.NpcSystem.Flocks

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, if(), Enqueue(), Perpetuum.Collections, TryDequeue(), PriorityQueue(), while()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, ToString(), CheckArguments(), Perpetuum, if(), foreach(), Command()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, SelectPrimaryTarget(), ToActiveAI(), Perpetuum.Zones.NpcSystem.AI, Exit(), Enter(), AttackHostile(), Update()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, LogMessage(), ChatLogFormatter, Format(), ChatLoggerFactory(), ChatLogEvent(), Perpetuum.Common.Loggers

### Community 771 - "Entity (Community 771)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, ContainerLogEntry, ClearLog(), and(), in(), LogsToDictionary(), SaveToDb()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, SelectRandomDirection(), if(), RandomMovement(), Perpetuum.Zones.Movements, Update(), Start()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnOkClick(), OnCancelClick(), if(), InitializeComponent(), RobotTemplateEditorWindow(), Perpetuum.AdminTool.Views

### Community 835 - "Entity (Community 835)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, if(), HandleRequest(), foreach(), ExtensionRevert, using()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Update(), NotImplementedException(), Get(), Delete(), Insert(), CreateVolunteerCEOFromRecord(), Perpetuum.Groups.Corporations

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, SparkSetDefault(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Sparks, if(), using()

### Community 837 - "Entity (Community 837)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, if(), FittingPresetApply(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.FittingPreset

### Community 836 - "Entity (Community 836)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, DeleteTree(), foreach(), LoadOrThrow(), DeleteTreeButNotRoot(), ForceUpdate()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, foreach(), using(), RedeemableItemRedeem()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Update(), if(), Perpetuum.Zones.NpcSystem.AI, ModuleActivator(), TryActiveModule(), Visit()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), foreach(), HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Markets

### Community 808 - "Entity (Community 808)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, ActiveHackingSAP(), OnModuleUse(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, if(), Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateAdd(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), using()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, RepathToTarget(), HunterSelfDestructAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, if(), Enter(), Update()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifactLoots(), if(), GetArtifacts(), GetArtifactInfo(), CreateArtifactFromRecord(), Perpetuum.Zones.Artifacts.Repositories

### Community 811 - "Entity (Community 811)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), DecorDescription, FindQuaternionRotationAndMirror(), FindQuaternionRotation(), GetServerPosition(), GetHomogeneousPosition(), Perpetuum.Zones.Decors

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, _presenceFactory(), Factory(), GetPresences(), LoadAll(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences, Update()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, PresenceRepository(), Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), PresenceLoad, LoadAllAsync(), while()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), BuildSnapshot(), Perpetuum.AdminTool.ViewModels, Save(), ConnectionSettingsViewModel(), var()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Rollback(), Commit(), Perpetuum.Data, Prepare(), GetValue(), Transactional, SetValue()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, Perpetuum.Zones.Teleporting, GetRandomTargetPosition(), if(), IsValid(), ToDictionary(), TeleportDescription

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, Perpetuum.Zones.Teleporting, IMobileTeleportToZoneMap, foreach(), GetDestinationZones(), GetAll(), MobileTeleportZoneMapCache()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToDictionary(), GetNextSpawnTime(), GetRespawnTime(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, Update(), ToString()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), foreach(), Perpetuum.Services.Sparks, DeleteRelatedExtensions(), ToDictionary(), Spark

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, Perpetuum.RequestHandlers, if(), foreach(), HandleRequest(), ReturnCorporationOwnderItems(), using()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, Start(), AnonymousProcess(), Create(), Stop(), Update()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if(), using()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, CombatEventArgs, KillingBlowEventArgs, Perpetuum.Zones.DamageProcessors, DamageTakenEventArgs, DemobilizerEventArgs

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, TakeDamage(), foreach(), CalculateKersValue(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), while()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, PopRelic(), BuildAndAddToZone(), Perpetuum.Services.Relics, if(), SetOutpost(), SAPRelic

### Community 694 - "Entity (Community 694)"
Cohesion: 0.25
Nodes (8): EPBonusEventService.cs, Update(), GetBonus(), GetTimeRemained(), CalculateNextState(), Perpetuum.Services.EventServices, Activate(), Start()

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), if(), GetTargets(), GangEffect, OnTick()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, IsRelated(), foreach(), CalculateValue(), if(), Perpetuum.Units, UnitProperty()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), AddEffectModifier(), CalculateValue(), if(), OptimalRangeProperty()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, StartMission(), MissionStartForRequest(), AdminMissionStartByRequest(), StartAsync(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, using(), while()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), if(), GetRandomPointSpotsFromTargets(), GetTerminalPositionsFromZone(), foreach(), GenerateMissionSpotsFromPositions()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, LineTo(), IsInRange(), for(), if(), GetAngle(), Perpetuum

### Community 653 - "Entity (Community 653)"
Cohesion: 0.25
Nodes (8): Robot.cs, CheckEnergySystemAndThrowIfFailed(), InitComponents(), GetRobotComponent(), foreach(), if(), StopAllModules(), ResetTimer()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): StaleOnlineFlagCensus.cs, StaleOnlineFlagCensus.cs, Start(), Report(), StaleOnlineFlagCensus(), Perpetuum.Services.Sessions, Update(), Stop()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, ILootGenerator, GetGenerators(), Generate(), GetInfos(), Perpetuum.Services.Looting

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader, GetAll(), CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Remove(), AwardPseudoThreats(), IPseudoThreatManager, Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), Update()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithFalloff(), WithAttacker(), WithDamage(), if(), WithExplosionRadius(), WithSourcePosition()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), OnUnitTileChanged(), OnUnitEffectChanged(), AcceptVisitor(), AddLock(), OnEnterZone(), Perpetuum.Zones.NpcSystem

### Community 666 - "Entity (Community 666)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), AddInfoToDictionary(), PerpetuumException(), Perpetuum.Services.ItemShop, if(), CreateASICoin(), CreateTMCoin()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, CalculateMaterialAndTimeEfficiency(), LoadItemAndResearchKit(), CalculateFinalResearchTimeSeconds(), if(), EndResearch(), return(), PerpetuumException()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Update(), Perpetuum.Services.Channels, Delete(), Insert(), GetAll(), IChannelRepository

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), DisplayException(), if(), catch(), foreach(), Perpetuum.Server

### Community 736 - "Entity (Community 736)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnCancelClick(), InitializeComponent(), AddSetThresholdWindow(), if(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 735 - "Entity (Community 735)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), OnSaveClick(), InitializeComponent(), NpcLootView(), OnAddClick(), OnReloadClick(), Perpetuum.AdminTool.Views

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddKey(), TranslationsViewModel(), RemoveSelected(), Save(), Perpetuum.AdminTool.ViewModels, Load(), TryAddLanguage()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationVolunteerForCeo(), if(), PerpetuumException()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CreateCorporationHangarStorage(), using()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), CategoryFlagsCatalog(), foreach(), Entry(), Describe(), Perpetuum.AdminTool.Entities

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, RefreshOriginalFromCurrent(), NpcLootSnapshot, ApplySnapshot(), NpcLootRow(), CreateNew(), Perpetuum.AdminTool.Loot

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, CreateUnit(), if(), catch(), GetAll(), ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), ISafeSpawnPointsRepository, Add(), GetAll(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, using(), HandleRequest(), if(), GateSetName, Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, if(), DoTeleportAsync(), DoTeleport(), Factory(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), for(), if(), ZonePlaceWall, using()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if(), GenerateNoise(), foreach(), while(), RandomWalkMineralNodeGenerator()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Insert(), Delete(), IMineralNodeRepository, GetAll(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), Invoke(), PresenceWithNoFlocks(), Perpetuum.Tests.Regression, Issue033EmptyFlockTests(), TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), IsAny(), return(), Perpetuum, IsAnyPrivilegeSet(), IsAdminOrGm()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, Perpetuum.Accounting, MtProductRepository, if(), Get(), CreateMtProductFromRecord(), GetAll()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Perpetuum.AdminTool.Views, OnFinishOrNextClick(), if(), InitializeComponent(), Close(), SeasonWizardWindow()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, if(), DoTeleportAsync(), catch(), Factory(), TeleportWithinZone()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAll(), CharacterProfileRepository, GetAllByAccount(), Get(), CreateCharacterProfileFromRecord(), Perpetuum.Accounting.Characters

### Community 717 - "Entity (Community 717)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, Perpetuum.Accounting.Characters, CleanUp(), CharacterCleaner(), if(), MissionForceAbort(), ProductionAbort()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, foreach(), Perpetuum.Zones.Scanning.Modules, if(), OnTargetScanned(), BuildScanResultPacket(), ScanItems()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, return(), BlockingInfo(), Equals(), Perpetuum.Zones.Terrains, HasFlags(), SetFlags()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, CombatDroneAI(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay(), if(), SetLock(), BuildPath(), while()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), if(), GangSetRole(), PerpetuumException()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, Perpetuum.AdminTool.Npc, ApplySnapshot(), FlockSnapshot, CreateNew(), FlockRow(), RefreshOriginalFromCurrent()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnCancelClick(), if(), InitializeComponent(), AddAutoMarketItemWindow(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnCancelClick(), foreach(), AddPresenceRowWindow(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, Perpetuum.Groups.Corporations, ClearVolunteer(), GetVolunteer(), catch(), AddVolunteer(), using(), TakeOverCeoRole()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), return(), public(), if(), DiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, ChangeModule(), InitModules(), foreach(), if(), EquipModule(), IsRobotNotAllowed(), return()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), GetUseResult(), CreateInteractionBeam(), CheckErrorAndOmitSwitchActive(), CanUseAndCheckError(), MissionSwitch(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, AddItem(), ReloadItems(), Perpetuum.Robots, RelocateItem(), AcceptVisitor(), SendUpdateToOwnerAsync()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, ResetDecayTimer(), OutpostDecay(), if(), OnUpdate(), DoDecay(), Perpetuum.Zones.Intrusion

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), VisitGravelLayer(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, if(), GenerateMineralNode()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, return(), if(), Perpetuum.Zones.Training, GetTrainingCorporation(), AcceptVisitor(), TrainingDockingBase()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), PerpetuumException(), if(), GangKick(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, Perpetuum.RequestHandlers.Gangs, GangLeave(), HandleRequest(), if(), using(), PerpetuumException()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitLock(), LockVisitor, ILockVisitor, Perpetuum.Zones.Locking, VisitUnitLock()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Mix(), IsApproximatelyEqual(), IsZero(), if(), IsInRange(), Clamp(), return()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), foreach(), for(), Init(), if(), ProcessStuff(), ProcessEnquedAreas()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Stop(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, Start(), foreach(), InterzonePresenceManager(), Update()

### Community 795 - "Entity (Community 795)"
Cohesion: 0.25
Nodes (8): Npc.cs, SetEP(), Npc(), if(), IsHostile(), EnqueueKill(), IsWalkable(), SearchForMissionOwnerAndSubmitKill()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, PresenceRow(), Perpetuum.AdminTool.Npc, ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), PresenceSnapshot

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, TradeSetOffer(), Perpetuum.RequestHandlers.Trades, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), lock()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, SendInsuranceListToCharacter(), DeleteInsurance(), return(), DeleteAndInform(), IsInsured(), if(), InsuranceHelper()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, Perpetuum.Services.ProductionEngine, IProductionCostReader, GetProductionCostByED(), GetProductionCostModByED(), ProductionCostReader(), ProductionCost

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), _action(), Perpetuum.Timers, if(), CreateWithRandom(), Update()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), RegisterDamage(), switch(), Perpetuum.Modules.AdaptiveAlloy, SetRenewRequired(), SetupEffect(), while()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, Perpetuum.RequestHandlers, if(), ItemShopBuy, HandleRequest(), using(), PerpetuumException()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialMultiplier(), foreach(), GetMaterialExtensionBonus(), GetFacilityInfo(), GetAdditiveComponent(), return(), Perpetuum.Services.ProductionEngine.Facilities

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, if(), CreateMemberInZone(), NormalFlock(), RespawnAllDeadNpcs(), ModifyRespawnMultiplier(), Log()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Perpetuum.Items, foreach(), ItemRepairer, Repair(), Visit()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): StaleOnlineFlagCensusTests.cs, Two_flags_on_one_account_with_no_session_are_both_counted(), A_flag_whose_account_has_no_session_is_counted_as_orphaned(), Nothing_is_orphaned_while_every_flag_has_a_session_behind_it(), The_census_reports_every_cycle_so_a_quiet_server_is_told_apart_from_a_dead_census(), The_census_takes_a_reading_as_soon_as_it_starts(), Perpetuum.Tests.Unit

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, switch(), Perpetuum.RequestHandlers, HandleRequest(), if(), BaseListFacilities()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, if(), GetProfitingOwner(), ProfitingOwnerSelector, Visit(), Perpetuum.Services.MarketEngine

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), if(), ReadMissionInProgressByRecord(), for(), foreach(), FindMyStructure()

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, ConvertBack(), EnumIntConverter, Convert(), if()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, AcceptVisitor(), if(), IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, ModifyCycleTime()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, Perpetuum.Services.TechTree, CachedTechTreeService(), NodeUnlocked(), AddInfoToDictionary(), GetUnlockedNodes()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresences(), AddPresence(), CreatePresence(), IPresenceManager

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Build()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Create(), IndustrialPrimaryLockSelectionStrategyBuilder(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategySelector()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.TechTree, TechTreeResearch

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), AddTemplateRelationRowWindow(), InitializeComponent()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports, ISparkTeleportRepository, GetCommon(), GetAllByCharacter()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneGetZoneObjectDebugInfo(), if(), PerpetuumException()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick(), NewEntityWindow()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, GetNameByZoneId(), return(), ZoneStorage, Perpetuum.Zones, Get()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Of(), Identifier(), OfNullableInt(), OfNullableLong(), Perpetuum.AdminTool.Editing

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Activate(), ServerWideEpBooster, Perpetuum.Items, Initialize(), AddProperty()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, NavigateToSeason(), NewSeason(), ShowPackagesPanel(), OnPropertyChanged(), LoadAsync(), catch()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, if(), ZoneSetRuntimeZoneEntityName, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, ProximityProbe, UpdatePlayerVisibility(), OnUnitsFound(), Perpetuum.Zones.ProximityProbes, GetNoticedUnits(), AcceptVisitor()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, HandleRequest(), AccountDelete(), if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): Zone.cs, UpdateUnits(), if(), UpdateSessions(), MeasureUpdate(), UpdatePlayerPresence(), foreach()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, if(), HandleRequest(), PBSSetReimburseInfo, Perpetuum.RequestHandlers, using()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, GetRegisteredCharacters(), Perpetuum.Zones.PBS, ReloadRegistration(), CharactersRegisterHelper(), GetMaxRegisteredCount()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, PBSSetStandingLimit, Perpetuum.RequestHandlers.Zone.PBS, using(), if(), HandleRequest()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, OnLoaded(), if(), InitializeComponent(), EconomyInsuranceView(), Perpetuum.AdminTool.Views

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), IsArmed(), Perpetuum.Zones.Effects, Detonate(), Arm()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Build(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), WithStrategy()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithDuration(), BeamBuilder(), if(), WithSourcePosition(), WithPosition(), WithTargetPosition()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel(), LoadAsync(), Refresh(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests.cs, StaleOnlineFlagsTests(), Clearing_stale_flags_says_nothing_when_none_were_set(), Clearing_stale_flags_only_matches_rows_that_are_actually_set(), Clearing_stale_flags_reports_how_many_it_cleared(), Perpetuum.Tests.Unit

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, for(), while(), foreach(), LayerFileIO(), if(), CreateTerrainDataFilename()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), CorporationDocumentConfig(), DeleteAllRegistered(), foreach(), ToDictionary(), if()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), Perpetuum.Groups.Gangs, if(), GangInviteInfo(), ForceRemove()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, if(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneSetReinforceCounter

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), ExpireWave(), DoSpawning(), OnSpawning(), CheckReinforcements(), DoBeams()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateDelete()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Missions, using(), MissionFlush()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetThresholds(), GetSetIdsForDefinition(), IEquipmentSetRepository

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, Perpetuum.Services.MissionEngine.Missions, InsertToDb(), FromRecord(), if(), MissionResolveInfo

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), if(), GetKioskInfo(), AcceptVisitor()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.29
Nodes (7): Logger.cs, Perpetuum.Log, Error(), DebugInfo(), Exception(), Logger(), DebugWarning()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), IZoneUnitRepository, Insert(), Delete()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, SapAttackers(), CreateSapAttackersSpawn(), SapAttackersRepository

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), CompositeArtifactGenerator(), foreach(), AddGenerator()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, UpdateAggro(), SpreadAggro(), NpcReinforcementSpawner(), if(), CleanupAllAttackers(), foreach()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Save(), Load(), if(), AppSettingsStore, Perpetuum.AdminTool.Settings

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Prepare(), TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, PerpetuumException(), ZoneNpcFlockSet(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, if(), foreach(), FindUnsupportedKeywords(), catch(), Perpetuum.Data

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, Perpetuum.Services.Looting, Generate(), GetInfos(), CompositeLootGenerator(), foreach()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, if(), foreach(), ActivityTypeOption(), ScoringModeOption(), ValidateStep1(), OnPropertyChanged()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Update(), Subscribe(), Perpetuum.Services.Daytime, OnSubscribe(), GetCurrentDayTime(), if()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, DeactivatePresence(), Perpetuum.Zones.NpcSystem, IsActivePresence(), SetActivePresence(), INpcPresence

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, foreach(), MarketFlush(), using(), HandleRequest()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, catch(), RebuildPickItems(), OnPropertyChanged(), foreach(), if(), RefreshFilter()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, if(), CleanEnvironmentWithMirrorAndTurns(), foreach(), CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns(), using()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, OnPropertyChanged(), HasValue(), if(), Perpetuum.AdminTool.Translations, TranslationRow

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onError(), _onCompleted(), AnonymousObserver(), _onNext()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), cast(), Delete(), FlockConfigurationRepository(), GetAll(), GetAllByPresence()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, PerpetuumException(), SelectAndStartRandomMission(), SelectAndStartConfigMission(), TriggeredMissionStart(), if(), GetFinishedAndLastMissions()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, Perpetuum.Services.Channels.ChatCommands, CommandDelegate(), IsAdmin(), IsAdminCommand(), commandMethod(), TryParseAdminCommand()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, RemoveInvite(), Stop(), Perpetuum.Groups.Gangs, GetInvites(), foreach(), OnGangDisbanded()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceBuy(), using(), if(), HandleRequest()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), GetAveragePriceByMarket(), Perpetuum.Services.MarketEngine, IsVisible(), GetBaseEid(), InsertAveragePrice()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), Clear(), IIndustrialValueManager

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), CoTEffect, SetCorePerTick(), Perpetuum.Zones.Effects, OnTick()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, LoadAccount(), Perpetuum.RequestHandlers, if(), SignInSteam(), PerpetuumException()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, CreateBossInfoFromDB(), if(), GetBossInfoByFlockID(), NpcBossInfoBuilder(), Perpetuum.Zones.NpcSystem

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, if(), PBSArmorRepairerNode(), EnergyStateFactory(), WarmUpEnergyState(), foreach(), ActiveEnergyState()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, ComputeAmountOnDeconstruct(), GetConstructionAmmoLootOnDead(), ComputeAmountOnDead(), GetByTargetDefinition(), Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), InitializeComponent(), OnCancelClick(), AttributeFlagsPickerWindow()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetCharacters(), SendMessageToPlayers(), ToPlayerOrGetOwnerPlayer(), Perpetuum.Zones, GetPlayer(), GetPlayerOrThrow()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, AccountUnban(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, Perpetuum.Groups.Gangs, foreach(), RemoveInvitesByGang(), GetInvite(), if()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnRemoved(), Perpetuum.Zones.Effects, InvulnerableEffect, if(), OnTick()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), if(), Perpetuum.Zones.Teleporting, foreach(), GetWorldTargets()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged(), InitializeMaterialLists(), OnActivityTypeChanged(), OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, for(), _flockConfigurationBuilderFactory(), DirectPresence(), CreateFlockConfigurationBuilder(), Perpetuum.Zones.NpcSystem.Presences, LoadFlocks()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, values(), Perpetuum.Groups.Corporations, if(), CorporationTransactionLogger, BuildCommand()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, InitializeComponent(), OnBackClick(), while(), Perpetuum.AdminTool.Views, SeasonDetailView()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, FittingPresetDelete, SendAllPresetsToCharacter(), HandleRequest(), using(), Perpetuum.RequestHandlers.FittingPreset

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, GetInvites(), RemoveInvite(), Perpetuum.Groups.Gangs, IGangInviteService, AddInvite()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, foreach(), if(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Pack(), PerpetuumException(), foreach(), if(), Perpetuum.Items, ItemPacker

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, ItemShopList(), PerpetuumException()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, if(), RandomFlockSelector(), foreach(), Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, NeuralyzerModule(), if(), foreach(), OnAction()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), HandleRequest(), NpcSetSafeSpawnPoint

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), LevelTerraformingOperation(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterDelete()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, StealthModule(), SetupEffect(), AddProperty(), Perpetuum.Modules.EffectModules, CalculateCorePerTick()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcPlaceSafeSpawnPoint, using(), HandleRequest()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, if(), IntrusionSetDefenseThreshold, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CharacterWizardData(), Perpetuum.RequestHandlers.Characters, HandleRequest(), LoadCwData(), CreateCharacterWizardData()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Get(), IAccountRepository, GetBySteamId(), GetAccessLevel(), Perpetuum.Accounting

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, ToDictionary(), if(), foreach(), Perpetuum.Zones.Teleporting, SelectMany()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, AccountOpenCreate(), if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, for(), action(), using(), Perpetuum, if()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, AddWithStack(), Perpetuum.Services.Looting, if(), foreach(), AddMany()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, if(), Activate(), PerpetuumException(), RespecToken, Perpetuum.Items

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterChanged(), MatchesFilter(), CategoryFlagsPickerViewModel(), if()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, if(), Update(), Remove(), AddOrRefreshExisting(), AwardPseudoThreats()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, CharacterRename(), if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, PerpetuumException()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Stop(), IProcess, Perpetuum.Threading.Process, Update(), Start()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, Perpetuum.RequestHandlers, if(), using(), ProximityProbeRegisterSet(), HandleRequest()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), DivideTicks(), Max(), Average(), Divide(), Perpetuum

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, GetTrade(), ITradeService, AddTrade(), ClearTrade()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), IThreatManager, Contains()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef, foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest(), catch()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, ZoneForceDeconstruct, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, Create(), AnonymousDisposable(), Perpetuum.Threading, if(), Dispose()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetNodes(), TechTreeInfoService, Perpetuum.Services.TechTree, GetGroupInfos(), GetPrices()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), Perpetuum, Factory, if(), TryCreate()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, SparkTeleportDelete(), using(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), ArtifactLootItems(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, if()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, if(), Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSRenameNode

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, if(), foreach(), SettingsLoader(), Perpetuum.Common, LoadSettingsFromFile()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, foreach(), CorporationDocumentOpen, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests, Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, OpenConnection(), Perpetuum.Tests.Integration.Infrastructure, InvalidOperationException(), if(), DatabaseFixture()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): Trade.cs, SetOffer(), SendFinishCommand(), GetItems(), Factory(), Perpetuum.Services.Trading, TransferItems()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, Perpetuum.AdminTool.Views, PresenceFlocksWindow(), InitializeComponent(), OnReloadClick(), OnCloseClick()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, BuildCommand(), if(), Log(), PerpetuumException(), Perpetuum.Common.Loggers

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitTeleport(), VisitMobileTeleport(), VisitMobileWorldTeleport(), Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, if(), return(), UnitHelper(), GetAllPublicDockingBases(), CreateUnit(), DockingBaseHelper()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckPvpState(), CheckCombatState(), CheckContainerType(), CheckActiveModules(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, HandleRequest(), if(), foreach(), ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, ToDictionary(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), AcceptVisitor(), if()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, UnlockSpark(), SetSparkState(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), SparkHelper(), if()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, EntityDefaultOptions(), return(), Position(), ToGenxyString(), Perpetuum.EntityFramework

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, EnqueueMiningLog(), Factory(), while(), Perpetuum.Zones, Update()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, OnApplyingEffect(), CanApplyEffect(), Perpetuum.Modules.EffectModules, AddProperty(), AcceptVisitor(), SetupEffect()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, if(), FieldTerminalInfo

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), lock(), ColoredConsoleLogger(), switch()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Clear(), ContainsKey(), CopyTo(), Contains(), TryGetValue(), Perpetuum.Collections

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), TryGetRobotFromZone(), switch(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ProximityProbeRemove

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, HandleRequest(), GetMyKillReports, switch(), Perpetuum.RequestHandlers, return()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Production, using(), ProductionRemoveFacility()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, ITechTreeService, GetUnlockedNodes(), AddInfoToDictionary(), Perpetuum.Services.TechTree, NodeUnlocked()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, fixed(), if(), Update(), while()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), EconomyNicFlowView(), await(), Perpetuum.AdminTool.Views, OnFirstLoaded()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, ZoneDrawAllDecors, HandleRequest(), catch(), Perpetuum.RequestHandlers.Zone, foreach()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, for(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, OnGathererMaterial(), if(), CalculateEp(), GathererModule(), Perpetuum.Modules

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter(), FittingPresetSave(), using()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, CylinderIntersection(), LineOfSight(), GetAltitude(), Perpetuum.Zones, LOSResult, for()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), if(), Perpetuum.RequestHandlers, HandleRequest(), RemoveAmmo()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, AddEffect(), IZoneEffectHandler, OnEnterZone(), RemoveEffect()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, Perpetuum.Services.ProductionEngine, OutpostResearchLab, OutpostRepair, OutpostPrototyper, OutpostMill, OutpostRefinery

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, DistanceConstants, if(), foreach(), GetEnumDictionary()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, AddSafeSpawnPoint(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, UpdateHostile(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Update(), ToAggressorAI(), Exit()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion, PerpetuumException(), IntrusionSAPGetItemInfo

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, Perpetuum.RequestHandlers, if(), PollAnswer, using(), HandleRequest()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), SampleEnvironment(), Perpetuum.Zones.Environments, IEnvironmentHandler, ListEnvironmentDescriptions()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Update(), OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), if(), while()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, using(), SendMailStatusAsync(), if(), BuildStatusMessage(), ExpiringPBSDockingBase(), OnFirst()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, ToDictionary(), WriteToSql(), Init(), Perpetuum.Services.ProductionEngine, Factory(), for()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, DbQuery(), ExecuteHelper(), SetParameter(), if(), foreach(), Execute()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, if(), using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDropRoles

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, if(), Perpetuum.Services.Relics.Relics, SetAlive(), PopRelic(), ArenaRelic

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, incrementLifeSpan(), if(), using(), PopRelic(), SetAlive(), SetLoots()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, ForceFactionStandings(), HandleRequest(), Perpetuum.RequestHandlers.Standings, using(), foreach()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, lock(), if(), PublishMessage(), catch(), NotifyListeners(), EventListenerService()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), if(), Perpetuum.Accounting.Characters, GetCharacterIDs(), ToCharacter()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, OnReloadClick(), PackagesView(), InitializeComponent(), Perpetuum.AdminTool.Views, if()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), GetHighScores(), IHighScoreService, Perpetuum.Services.HighScores, GetCharacterHighScores()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.29
Nodes (7): Scanner.Npc.cs, GetNpcScanPosition(), foreach(), Visit(), Position(), Perpetuum.Zones.Scanning.Scanners, PerpetuumException()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, AutoMarketView()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, ConfirmSqlWindow(), InitializeComponent(), OnConfirmClick(), OnCancelClick()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, Clear(), Add(), ChangeQueue, AddNewEntityName()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, Perpetuum.RequestHandlers.Missions, using(), HandleRequest(), MissionDeliver(), if()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, if(), CorporationHangarPayRent, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, AccountConfirmEmail(), if(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterCheckNick(), catch()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, UpdateGlobalPurchaseCount(), PerpetuumException(), CheckStanding(), ItemShop(), GetAll(), if()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, GetAverageWorldPriceByComponents(), GetDefaultPrice(), GetAveragePrice(), Perpetuum.Items, Factory(), LoadPrices()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, action(), SetHomeRange(), Factory(), WithIDGenerator(), FromDictionary(), Perpetuum.Zones.NpcSystem.Flocks

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToGuardCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToAttackCombatDroneAI(), Update(), ToRetreatCombatDroneAI()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, AccountGet(), if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, AddKeyWindow(), OnAddClick()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, using(), CorporationInviteReply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, HandleRequest(), using(), if(), Perpetuum.RequestHandlers.Socials, SocialDeleteFriend

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, GetHashCode(), FromDelta(), ToString(), return(), IsBetween(), Perpetuum

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneDecorSet

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetType(), SetSourceZone(), SetSourceTeleport(), SetTargetZone(), SetTargetTeleport()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Factory(), while(), Update(), EnqueueHarvestLog(), Perpetuum.Zones, HarvestLogEntry

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, ForceDock, HandleRequest(), Perpetuum.RequestHandlers, ForceDockAdmin(), using()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, LoginWindow(), InitializeComponent(), if(), PwdBox_PasswordChanged()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, Convert(), Converter, InsertToDb(), DeleteFromDb(), GetAllByCharacter()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, if(), OnStateChanged(), Perpetuum.Host, catch(), HostStateService

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, if(), foreach(), HandleRequest(), CharacterGetProfiles()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, using(), HandleRequest(), CorporationSetMembersNeutral(), foreach(), Perpetuum.RequestHandlers.Corporations

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToBytes(), Parse(), Perpetuum, ToString(), Message()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, DiscordIntegrationMessage(), UpdateChannel(), ChannelManager(), LeaveChannel(), foreach(), if()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, HandleRequest(), foreach(), catch(), Perpetuum.RequestHandlers.Markets, MarketGetInfo

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, OnTakeOver(), IncrementPlayerScore(), foreach(), IncrementNpcScore(), OnDamageTaken()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), GetProperties(), CreateEffect(), UpdateAllProperties(), Perpetuum.Modules.EffectModules

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, KioskInfo, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): NpcScannerAmmo.cs, NpcScannerAmmo.cs, NpcScannerAmmo(), AcceptVisitor(), GetScanRange(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Perpetuum.Zones.ZoneEntityRepositories, Delete(), Insert(), DefaultZoneUnitRepository()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, if(), Perpetuum.Zones.ZoneEntityRepositories, foreach(), DefaultZoneUnitReader(), GetAll()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), RobotTemplateRequestHandler(), SendRobotTemplateList(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), foreach(), if(), HasDuplicatePointTypes(), RemoveResearchCost(), RemoveEnablerExtension()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, LongIDGenerator(), Perpetuum.IDGenerators, CreateLongIDGenerator(), CreateIntIDGenerator(), IntIDGenerator()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, ZoneItemShopList, PerpetuumException(), HandleRequest(), if()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, GetCalibrationDefaults(), if(), RandomResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, if(), Check(), Argument(), PerpetuumException(), Perpetuum

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, HandleRequest(), CorporationHangarSetAccess, Perpetuum.RequestHandlers.Corporations, if(), using()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, Perpetuum.RequestHandlers.Missions, MissionReset(), HandleRequest(), if(), using()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Prepare(), Rollback(), _onCommit(), Perpetuum.Data, Commit(), InDoubt()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), if(), ProcessNpcThreats()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, SetupEffect(), AcceptVisitor(), OnError(), Perpetuum.Modules.EffectModules, CanApplyEffect(), OnApplyingEffect()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, Perpetuum.RequestHandlers, return(), GetDefinitionConfigDict(), GetDefinitionConfigUnits(), HandleRequest()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, InsertMember(), if(), GangRepository(), PerpetuumException(), NotImplementedException(), foreach()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, if(), InsuraceFacility(), foreach(), InsuranceBuy(), return(), GetInsurancePrice()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, PlaceOneType(), SendDrawFunctionFinished(), GenerateRandomPointsOnly(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Perpetuum.Zones.Locking.Locks, Equals(), if(), AcceptVisitor(), TerrainLock()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), IsBlocked(), DamageToPlantOnArea(), if(), for(), ClearPlantBlocking()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, ToDictionary(), Perpetuum.Services.Relay, for(), GoodiePack, if()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): IState.cs, _onExit(), _onUpdate(), IState, Create(), Perpetuum.StateMachines, _onEnter()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), CompareTo(), while(), VisitLiquidLayer(), VisitOreLayer()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnSeasonCountChanged(), Perpetuum.AdminTool.Packages, OnNameChanged(), OnItemCountChanged(), OnPropertyChanged()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, AcceptVisitor(), OnAction(), ModifyValueByReactorRadiation(), AddProperty(), OnError(), Perpetuum.Modules

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, PassiveHackingSAP(), foreach(), CheckInactivePlayers(), CheckPlayersInRange(), if(), UpdatePlayerScores()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, using(), MissionStart(), if(), HandleRequest()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, Perpetuum.Zones.NpcSystem.Reinforcements, GetActivePresence(), GetAllActivePresences(), HasActivePresence(), if(), ToString()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, ToDictionary(), FeedWithItems(), GetDebugInfo(), PBSActiveObjectAction(), CoreFromEnergyWell(), Perpetuum.Zones.PBS.Reactors

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, if(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, BaseGetMyItems()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AddProperty(), AcceptVisitor(), Perpetuum.Modules, UpdateProperty(), ArmorRepairModule(), ArmorRepairerBaseModule()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, if(), HandleRequest(), ChannelCreateForTerminals(), Perpetuum.RequestHandlers.Channels, foreach()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, CoreBoosterModule(), ConsumeAmmo(), OnAction(), Perpetuum.Modules, if()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, if(), AccountBan(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, if(), WriteSuccessLog(), PerpetuumException(), AdvanceTarget_WithQuantity(), MissionTargetInProgress(), Advance_SimpleTarget()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, CopyToClipboard(), SaveAs(), if(), Perpetuum.AdminTool.Export, ExportScriptViewModel()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, using(), if(), HandleRequest(), ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), return(), Perpetuum.ExportedTypes, HasFlag(), EntityAttributeFlags()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, HeuristicCalculator(), Perpetuum.PathFinders, Calculate(), Heuristic(), _calculator()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, FirearmWeaponModule(), CheckAccuracy(), AddProperty(), Perpetuum.Modules.Weapons, GetDamageBuilder()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.29
Nodes (7): Module.cs, AddProperty(), foreach(), OnUpdateProperty(), Module(), if(), ApplyRobotPropertyModifiers()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, GetAll(), ITeleportDescriptionRepository, Insert(), UpdateActive()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, if(), HandleRequest(), ExtensionBuyEpBoost(), using(), Perpetuum.RequestHandlers.Extensions

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, if(), FillBufferWithCurrentAltitude(), return(), ExecuteTerraforming(), CalculateBufferOffset(), DisplaySlopesFromBuffer()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone, ZoneSetLayerWithBitMap()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, foreach(), Perpetuum.Timers, Add(), TimerList, Update()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): LandMine.cs, CheckDeploymentAndThrow(), IsDetected(), OnDead(), if(), UpdateVisibility(), GetThis()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategyBuilder()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), GangInvite(), if(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Update(), ToHunterSelfDestructAI(), ToHunterRetreatAI(), Enter(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnPresenceExpired(), if(), OnSpawned(), OnUpdate(), foreach()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, using(), Perpetuum.RequestHandlers.Socials, if(), HandleRequest()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationSearch, PerpetuumException()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), ProductionLineStart(), if(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), InsuranceQueryTests, Perpetuum.Tests.Integration.Data, The_insurance_price_recalculation_procedure_exists(), The_insurance_prices_query_runs_and_returns_the_expected_columns()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), HighScoreService, GetHighScores(), GetCharacterHighScores(), Perpetuum.Services.HighScores, where()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnError(), ModifyValueByReactorRadiation(), AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnAction()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): SessionDiagnostics.cs, SessionDiagnostics.cs, DescribeCensus(), DescribeClosing(), Perpetuum.Services.Sessions, DescribeStaleLogin(), Seconds()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, SendSafeSpawnPoints(), HandleRequest(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, Perpetuum.Zones.Artifacts.Repositories, ZoneArtifactRepository(), InsertArtifact(), values(), DeleteArtifact()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, HandleRequest(), TransportAssignmentTake, TakeTransportAssignment(), Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, if(), MarketGetDefinitionAveragePrice(), PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Insert(), GetAll(), Perpetuum.Robots.Fitting, CharacterFittingPresetRepository(), Get()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, IArtifactReader, GetArtifacts(), GetArtifactLoots()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), OnCancelClick(), NewTemplateWindow(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, InitializeComponent(), AddNpcLootRowWindow(), OnCancelClick(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, GetIntrusionLootInfos(), GetNpcLootInfos(), GetFlockLootInfos(), ILootService

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, LargeHarvesterModule(), catch(), CreateBeam(), DoHarvesting(), if(), Perpetuum.Modules

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, foreach(), catch(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, PresenceFlocksViewModel()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), SetupEffect(), ArmorHardenerModule, Perpetuum.Modules.EffectModules, if()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, while(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks(), RobotTemplateSlotViewModel(), CategoryFlagsMask(), OnModuleDefinitionChanged()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, Clear(), Add(), IBeamService

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), Perpetuum.Robots.Fitting, GetAll(), CorporationFittingPresetRepository()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationGetDelegates

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations(), foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, TrashItems(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, if(), AutoMarketRepository(), while(), new(), using()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), Modify(), ItemPropertyModifier(), Create(), if()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, HandleRequest(), Dock, using(), Perpetuum.RequestHandlers.Zone

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, if(), Perpetuum.Services.Mail, toDictionary()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), CorporationPayOut, using(), Perpetuum.RequestHandlers.Corporations

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Channels, ChannelLeave()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), OnConnectionCreated(), Init(), AddToDictionary(), Perpetuum.Zones.PBS.ProductionNodes

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), return(), ValidateMessage()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, switch(), HandleCorporationCommand(), Factory(), GetOrAddCorporation(), Perpetuum.Groups.Corporations

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, if(), Perpetuum.Zones.Training, UseItem()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, ToAggressorAI(), SentryTurretIdleAI(), if(), Perpetuum.Zones.NpcSystem.AI

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, PlantRule(), ToString(), return(), CheckConsistency(), GetBlockingHeight()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DoExtractMinerals(), CheckEnablerEffect(), DrillerModule(), foreach()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinModerate(), HandleRequest()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, HandleRequest(), CorporationSetColor, using(), Perpetuum.RequestHandlers.Corporations

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, OnFilterTextChanged(), MatchesFilter(), AddSetMemberViewModel(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzonePresence(), OnPresenceExpired(), if(), InterzoneRoamingPresence(), OnFlockRemoved()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), EnergyStateFactory(), ActiveEnergyState(), if(), WarmUpenergyState()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), GetZoneConfigDictionary(), GetZoneInfo()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), Perpetuum.RequestHandlers, GetNews, HandleRequest()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, catch(), if(), LogExceptions()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), Enter(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, ToString(), ToDictionary(), VolunteerCEO, Perpetuum.Groups.Corporations

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Stop(), Perpetuum.Threading.Process, catch(), if(), Start()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, using(), Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelCreate()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), RobotTemplateRelationRepository(), while(), Perpetuum.AdminTool.Templates

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, CalibrationCapsuleRecord(), CalibrationProgramCapsule(), Activate()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, IsHostile(), IndustrialTurret(), if(), EjectCargo(), Kill()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, InactiveAI(), ToInactiveAI()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, HandleRequest(), using(), RequestInfiniteBox, Perpetuum.RequestHandlers

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentGiveUp

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, HandleRequest(), using(), RobotEmpty, Perpetuum.RequestHandlers

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, using(), TransportAssignmentRetrieve, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), if(), CharacterSearch

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), Ping

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, DoTeleport(), Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategy, ITeleportStrategyFactories

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, HandleRequest(), FittingPresetList, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate(), HandleRequest(), using()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, Perpetuum.Services.Social, if(), SocialService, GetCharacterSocial()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, RecordingLoggerTests(), Perpetuum.Tests.Unit, Info_is_recorded(), Exception_is_recorded_as_an_exception_event()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, foreach(), EpForActivityDailyLog, Perpetuum.RequestHandlers, HandleRequest()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): StackTo.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, StackTo, catch()

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, PerpetuumException(), if(), CreateDeployableItem(), CanDeploy(), Perpetuum.Deployers

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentTransfer, using()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, Visit(), SelectSpawnPosition(), UndockSpawnPositionSelector

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), ProductionSpawnCPRG, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetGroupInfos(), GetNodes(), Perpetuum.Services.TechTree, CachedTechTreeInfoService()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), ReprocessQuery(), Reprocessor(), if(), RealMaxSlotsPerCharacter()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, Perpetuum.Accounting, ForceConfirmEmail(), Account, ToDictionary()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, Perpetuum.Zones.Teleporting, foreach(), GetStrongholdTargets(), StrongholdTeleportTargetHelper()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogClear, using()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), IZoneManager, ZoneManager, TryGetPlayer(), Perpetuum.Zones

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), foreach(), ItemPriceHelper(), if(), Visit()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), GetPropertyModifier(), IPropertyModifierCollection

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, MailUsedFolders, Perpetuum.RequestHandlers.Mails, if(), HandleRequest()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, Perpetuum.Bootstrapper.Modules, if(), Load(), RelicsModule

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), ToDictionary(), AcceptVisitor(), Activate()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), ZoneDecorLock, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, VisitGravelLayer(), LayerVisitor, MineralLayerVisitor

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), ExportScriptWindow(), OnCloseClick()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, HandleRequest(), CorporationForceInfo, using(), Perpetuum.RequestHandlers.Corporations

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, BuildCommand(), CharacterTransactionLogger, Perpetuum.Accounting.Characters, if()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, HandleRequest(), switch(), Perpetuum.RequestHandlers.Zone

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, CheckBlockingAndThrow(), Perpetuum.Zones.Gates, Deploy(), GateDeployer()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, if(), PBSNodeInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, LazyInitCycleTime(), OnUpdate(), PBSActiveObjectAction(), PBSActiveObject(), Perpetuum.Zones.PBS

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), ZoneDrawBeam, Perpetuum.RequestHandlers.Zone

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, CopyFromStreamToArea(), CopyAreaToByteArray(), Perpetuum.Zones.Terrains

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, ZoneFillGroundTypeRandom, PickRandom(), IsGroundTypeFilled(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, LoadExtensionCategories(), ExtensionCategoryList()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, ConvertBack(), Perpetuum.AdminTool.Common, LongToForegroundConverter, Convert()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, GetInfos(), Perpetuum.Services.Looting, Generate(), NullLootGenerator

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), EquipAmmo(), using(), Perpetuum.RequestHandlers

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), ToDictionary()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, ProductionResearch(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit, HandleRequest()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Enter(), ToHunterPatrolAI(), Update(), ToHunterRetreatAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), SendReimburseInfo(), if(), Perpetuum.RequestHandlers

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, return(), Perpetuum.Containers.SystemContainers, DefaultSystemContainer, Create()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): FakeAccountRepository.cs, FakeAccountRepository(), Perpetuum.Tests.Fakes.Sessions, Insert(), Update(), GetBySteamId()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAdminTake(), using()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, AddLogEntry(), ContainerLogger(), if(), WriteLog(), foreach()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), Perpetuum.RequestHandlers.Production, HandleRequest(), if()

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, switch(), CheckDockedState(), Create(), IContainerAccessChecker

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, Perpetuum.Services.ExtensionService, WasExtensionPointsCheckToday(), GiveExtensionPointsService, Update(), DoGiveExtensionPointsToAccounts()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), return(), ToString(), GetHashCode(), Perpetuum

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToEscortIndustrialDroneAI(), Enter()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), ForceStanding(), Perpetuum.RequestHandlers.Standings, using()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Perpetuum.Zones.NpcSystem, Initialize(), OnSummonSuccess(), NpcEgg

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials, LoadMaterials()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Perpetuum.Log.Formatters, DelegateLogEventFormatter(), Format(), _formater()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetGroupInfos(), Perpetuum.Services.TechTree, GetNodes(), ITechTreeInfoService

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, int(), ToString(), if(), GetHashCode()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), VolunteerCEOProcessor(), Update(), Perpetuum.Groups.Corporations

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Init(), Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), RandomFlockReader

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCleanUp()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), if(), MaxLockedTargetsProperty()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, CompositeLogger(), foreach(), Perpetuum.Log.Loggers, Log()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, GetBeamDelay(), if(), GetBeamByDefinition()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, DeleteArtifact(), InsertArtifact(), IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, Perpetuum.Services.MarketEngine, MarketAveragePriceEntry(), LoadAveragePrice(), if()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, lock(), HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, AddProperty(), Initialize(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader, GetByDefinition(), Init(), Perpetuum.Items

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), if(), GangInviteService(), AddInvite(), Start()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), LoadCloneExtendedAsync(), LoadAsync(), IN(), Perpetuum.AdminTool.NewItem

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetEffect

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest(), TransportAssignmentCancel

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), ProductionInsuranceDelete()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, AffectOutpostStability(), HandleMessage(), if()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, GetPlayerKiller(), GetMessage(), NpcMessage()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if(), DiscordIntegrationHandler()

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogSet, using()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, AreaBombDeployer(), Perpetuum.Deployers, CanDeploy(), if()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, foreach(), CharacterList(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, HandleRequest(), CorporationCreate(), Perpetuum.RequestHandlers.Corporations, foreach()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteDelete, using()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, RemoveMissionStructure, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), foreach(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Wallet(), GetBalance(), ToString(), Perpetuum.Wallets, OnCommited()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, using(), HandleRequest(), ProductionCancel(), Perpetuum.RequestHandlers.Production

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, using(), CreateBeam(), Perpetuum.Modules.Terraforming, OnAction(), ConsumeAmmo()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, foreach(), if(), Perpetuum, IsNullOrEmpty()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): Behavior.cs, RemoteControlledTurretBehavior(), Create(), AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, GetTagger(), Tag(), ITaggable, Perpetuum.Units

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Update(), Perpetuum.Services.Relay, ServerInfoService(), if()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType(), CheckPvpState(), CheckCombatState()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): ServerWideEpBonusRepository.cs, GetForUpdate(), Get(), Save(), Perpetuum.Services.EventServices, ServerWideEpBonusState()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), ZoneMakeGotoXY()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, CreateFromDictionary(), ToDictionary(), OnBuild(), Perpetuum.Items.Templates, OnValidate()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetEnablerExtensions(), GetAllRaceExtensions(), if(), ExtensionReader(), GetCharacterDefaultExtensions()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), Perpetuum.Log.Loggers, Log(), _logger()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, PerpetuumException(), NotImplementedException(), SparkTeleportRepository(), if(), CreateFromRecord()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), DirectionalScannerAmmo, AcceptVisitor()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, using(), HandleRequest(), TransportAssignmentDeliver, Perpetuum.RequestHandlers.TransportAssignments

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), CorporationHangarSetName, using(), Perpetuum.RequestHandlers.Corporations

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), Perpetuum.Services.Social, ToDictionary(), ToString()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, Perpetuum.RequestHandlers, HandleRequest(), GoodiePackRedeem(), using()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, MassMailSend, using(), Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), if(), Perpetuum.Zones.PBS, Update()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, TrainingReward(), GetAllRewards(), Perpetuum.Zones.Training.Reward, TrainingRewardRepository()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), INpcReinforcementsRepository, CreateNpcBossAddSpawn()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), ArtifactRefresher, Update(), Perpetuum.Services

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, ExtensionTest()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), CachedRobotTemplateReader(), Perpetuum.Items.Templates, Init()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, LoadItem(), if(), Perpetuum.Items.Helpers, LoadItemOrThrow(), PerpetuumException()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), return(), if(), foreach(), PBSEnergyWell()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketInsertStats

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, FindNextRoamingPosition(), FindSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, AddEffectModifier(), foreach(), IsRelated(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, ReturnToHomePosition(), ToAggressorAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Exit()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), Perpetuum.Zones.Effects, EffectPacketBuilder(), Build()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, if(), RelicLoot(), RelicLootItems(), GetLootItemBuilder(), RelicLootGenerator()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), Update(), return(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionUnrepairItem, using()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, MassMail, Perpetuum.Services.Mail, ToDetailedDictionary(), ToSimpleDictionary()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Delete(), Perpetuum.Robots.Fitting, Insert(), if(), Update()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, HandleRequest(), PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest(), PBSBreakConnection

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, foreach(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories, HandleRequest(), GenerateTerritoryDictionary()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, PBSConnection(), AddWeight(), if(), GetHashCode(), WriteLog()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), CorporationDeleteApplication, if(), Perpetuum.RequestHandlers.Corporations

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, using(), MissionSpotPlace, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterTransferCredit

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, if(), CharacterSetNote

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), MissionStartFromZone(), using()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarFolderSectionDelete()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, using(), HandleRequest(), CorporationDocumentUpdateBody, Perpetuum.RequestHandlers.Corporations

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, AcceptVisitor(), LimitedBoxContainer, if(), Perpetuum.Containers

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, MailMoveToFolder, HandleRequest(), using()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), MassMailOpen, using(), Perpetuum.RequestHandlers.Mails

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountCreate()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), ZoneRemoveByDefinition, Perpetuum.RequestHandlers.Zone, foreach()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), NullMovement, Perpetuum.Zones.Movements, Update()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), foreach(), HandleRequest()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, UpdateVisibility(), GetThis(), CreateInfoDictionaryForProximityProbe(), if(), GetVisibleUnits()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, OnStartup(), if(), Shutdown(), Perpetuum.AdminTool

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), HandleRequest()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, PopulatePicks(), RebuildSlots(), if(), foreach(), LoadFromGenxy()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, FlockLoad, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), LoadAllAsync()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, CorporationDeleteMyApplication

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, GlobalTimer(), IsPassed(), Perpetuum.Timers, if()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverSingleMission(), GenerateDeliveryHelpers(), DeliverMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, PerpetuumException()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, MissionArtifactGenerator(), GenerateArtifacts(), if()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, RequestStarterRobot, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), ChangeState(), Perpetuum.StateMachines, FiniteStateMachine

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, Build(), Perpetuum.Zones.Training.Reward, TrainingRewardBuilder(), if()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, lock(), Clear(), Log(), Perpetuum.Tests.Fakes

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, ZoneSOS(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, Perpetuum.Zones.Intrusion, StabilityBonusThreshold(), ToDictionary(), ToString()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, Perpetuum.RequestHandlers, HandleRequest(), LoadAggregateInfos(), GetAggregateFields()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), Perpetuum.RequestHandlers.Gangs, if(), HandleRequest()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionSiteInfo

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, AddProperty(), FieldEccmEffectGenerator(), ApplyFieldEffect(), if(), GetTargetsByPosition()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, for(), if(), IsValidPosition(), Perpetuum.Zones.Terrains

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Perpetuum.Items.Templates, Validate(), ToDictionary(), Build(), Create()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockSetParameter, if()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, Perpetuum.Modules, SetupEffect(), AddProperty(), GangModule()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), lock(), OnRequipUnit(), ProcessDamage(), DamageProcessor()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, Perpetuum.Zones.Terrains, INotifyLayerUpdated, LayerAreaUpdated(), LayerUpdated()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, SetCredit(), Perpetuum.Accounting.Characters, GetCredit()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, if(), BuildConnectionString(), ConnectionSettings, Perpetuum.AdminTool.Settings

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, SetDecor(), if(), catch(), DecorHandler(), return()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Multiply(), ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationCeoTakeOverStatus()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), RedeemableItemList()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), if(), Perpetuum.Services.Sparks, ToDictionary()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStandingForDefaultCorporations(), GetStandingForDefaultAlliances(), GetStanding()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, Perpetuum.Services.ItemShop, CreateTargetItem(), RemoveFromContainer(), ToDictionary(), CheckGlobalLimit()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), using()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), Query(), for(), foreach(), Perpetuum.Collections.Spatial

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Size(), Perpetuum.Collections.Spatial, Grid, CalculateGridSize()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), DetectionModule()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneNpcFlockDelete()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Open(), LootInfo(), Gift(), Perpetuum.Items

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, IPresenceConfigurationReader, GetAll(), Get(), Perpetuum.Zones.NpcSystem.Presences

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), catch(), if(), TryAdd(), OnPropertyChanged()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), foreach(), Perpetuum.Robots, if()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateBuybackOrdersChanged(), OnAmountChanged(), OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, using(), CorporationVoteStart, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactRepository, DeleteArtifact()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneKillNPlants

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Contains(), LazyLookup(), Perpetuum.Collections, GetEnumerator()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), AddNews

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, lock(), if(), Install(), Perpetuum.Tests.Infrastructure

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Scanner(), Perpetuum.Zones.Scanning.Scanners, OnMineralScanned(), Factory()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneSampleDecorEnvironment

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), foreach(), Build(), Perpetuum.Units

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, RegisteredPlayer(), OnPeriodOver(), foreach(), AlarmSwitch(), if()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, Destination(), CustomRiftConfigReader(), CustomRiftConfig(), GetById(), if()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, switch(), GetValueByPlantType(), CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Missions, MissionGetOptions()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, GetArtifacts(), Artifact(), TrainingZoneArtifactReader, Perpetuum.Zones.Artifacts.Repositories

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, IBlobHandler, Perpetuum.Zones.Blobs, ApplyBlobPenalty(), UpdateBlob()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), MassMailDelete, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, InverseBoolConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, if(), PBSFeedableInfo, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), BuildScanResultPacket(), HandleOffensivePVPCheck(), ItemScannerModule()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): PlantRuleTests.cs, PlantRuleTests.cs, PlantRule_Health_ClampedToByteRange(), Perpetuum.Tests.Unit, PlantRule_Devrinol_ConcreteLayer_Has50kEffectiveHealth(), PlantRuleTests

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, Clear(), HandleRemovedCacheItem(), foreach(), DateTimeOffset(), Perpetuum

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MailOpen

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, using(), HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, TryGetMiningAmmoModifier(), CalculateValue(), ApplyMiningAmountModifier(), AddProperty(), Perpetuum.Modules

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, SignOut, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, using(), HandleRequest(), SetRobotTint, Perpetuum.RequestHandlers

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), StackSelection, HandleRequest(), Perpetuum.RequestHandlers

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), CompositeArtifactReader(), AddReader()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, Perpetuum.Zones, FindContainer(), FindContainerOrThrow(), ZoneExtensions, foreach()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, GangCreate(), using(), HandleRequest()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPSubmitItem, using()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Perpetuum.Items, Visit(), Unpack(), ItemUnpacker

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), Perpetuum.RequestHandlers.Extensions, ExtensionFreeAllLockedEpByCommand(), HandleRequest()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, WeatherEventListener(), _onNext(), WeatherMonitor()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetRandomPosition(), Ground(), Perpetuum, GetCenter(), Point()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Build(), Perpetuum.Builders, AnonymousBuilder(), builder()

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterIsOnline()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneClearWalls

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionRepair()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), TryGetWeatherMessage(), GetEffect(), HandleMessage(), Perpetuum.Services.EventServices.EventProcessors

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), ISeasonService, Perpetuum.Services.Seasons, OnCharacterLogin()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionAdminListAll(), foreach()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, CorporationRename(), HandleRequest(), using()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): ServerWideEpBonusState.cs, ServerWideEpBonusState.cs, ServerWideEpBonusState(), IsActive(), Perpetuum.Services.EventServices, GetRemaining()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), AppendTopScoresToPacket(), DestructionSAP(), GetWinnerCorporationEid(), OnDead()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), if()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Update(), TurretAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, ToActiveAI()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadThresholdsAsync(), LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets, LoadAggregateFieldsAsync(), LoadAllSetsAsync()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): PathFindService.cs, lock(), if(), catch(), while(), PathFindService()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, if(), for(), WriteHexInteger(), WriteChar(), GenxyWriter()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, if(), DecreaseMedicineAmount(), InitMedicine(), return(), WallHealerDeployer()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), GetLootItems(), foreach(), IsInAssignment(), if()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, DelegateConverter(), _converter(), Perpetuum.Converters, Convert()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetReinforceOffset

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Artifact(), Perpetuum.Zones.Artifacts, ToString()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, Perpetuum.Zones.Terrains, IAltitudeLayer, return(), GetAltitude(), GetValue()

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, using(), ProximityProbeSetName(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, SendReimburseInfo(), Perpetuum.RequestHandlers, HandleRequest(), PBSGetReimburseInfo

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString(), PresenceConfiguration()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update(), ToRetreatIndustrialDroneAI(), ToGatheringIndustrialDroneAI(), Enter()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), ICharacterExtensions, Perpetuum.Services.ExtensionService, Get()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneItemShopBuy

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): Observer.cs, Perpetuum.Reactive, Dispose(), Observer, OnError(), Subscribe()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), MarketStateRequestHandler(), Perpetuum.RequestHandlers.Markets, GetMarketState()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteSetTopic, using()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), YellowPagesSubmit(), if(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), Perpetuum.Zones.Effects.ZoneEffects, catch(), GetStaticZoneEffects()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, UseItemVisitor(), if(), Perpetuum.RequestHandlers.Zone, Visit()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), ItemInfo(), Perpetuum.Zones.Terrains.Materials, MaterialInfo

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, JumpAnywhere(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, HasAccess(), foreach(), return(), CheckAllowedTypesForAddAndThrowIfFailed(), if()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, catch(), OnPBSStopFacility(), using(), OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.33
Nodes (6): HomingAI.cs, Enter(), Perpetuum.Zones.NpcSystem.AI, Update(), FillModuleActivators(), ToHomeAI()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), GetHashCode(), Node(), Perpetuum.Zones.NpcSystem.AI

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailDelete, using()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, Perpetuum.RequestHandlers, HandleRequest(), MineralScanResultUploadFromItem, using()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), foreach(), PresenceManager(), AddPresence(), if()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, HandleRequest(), using(), ExtensionReset, Perpetuum.RequestHandlers.Extensions

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, UpdateNews, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), Perpetuum.Data, ToEnumerable(), return()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, HandleRequest(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production, using()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSampleEnvironment

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, randomQuantity(), ToString(), ToDictionary(), GetHashCode(), Perpetuum.Items

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToEscortCombatDroneAI()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetBaseDeconstruct, using()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AddProperty(), AcceptVisitor(), Perpetuum.Modules, OnError(), OnAction()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, PerpetuumException(), CanUse(), GenxyException(), if(), switch()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), ItemCountOnZone()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, if(), HandleRequest(), CharacterSettingsGet, Perpetuum.RequestHandlers.Characters

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Packet(), Build(), ErrorPacketBuilder(), Perpetuum.Players

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, PseudoThreat(), Update()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), HandleRequest(), MissionAbort(), Perpetuum.RequestHandlers.Missions

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, ProductionPrototypeStart(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), GetMember(), SendToAll(), if(), Channel()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), AutoMarketStatisticsViewModel(), CanRefresh(), Perpetuum.AdminTool.ViewModels, Translate()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), if(), foreach(), SetComponents(), RandomCalibrationProgram()

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, ZoneCopyGroundType(), HandleRequest(), for()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, ProcessCircleHardEdge(), for(), UpdateControlInfoWithinRange(), if(), using()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), if()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, GetLayerByType(), GetMaterialLayer(), Perpetuum.Zones.Terrains

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, HandleRequest(), RedeemableItemActivate(), using(), Perpetuum.RequestHandlers

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, ProductionCPRGForge(), Perpetuum.RequestHandlers.Production, HandleRequest(), using()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, if(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, Visit()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, Generate(), Build(), IsPassable(), while()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), HandleRequest(), CorporationDocumentCreate, Perpetuum.RequestHandlers.Corporations

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, Perpetuum.Services.Relay, ConfigOnlyAllowAdmins(), SendStateToClient(), IRelayStateService

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateBuild(), using(), HandleRequest()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), Build(), SetID(), With(), WithDefinition()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, BaseGetInfo(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), LoadAllAsync(), NpcLootRepository(), Perpetuum.AdminTool.Loot

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, Build(), GetWreckBeamType(), Perpetuum.Units, WreckBeamBuilder()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, AdminCommandRouter(), ParseAdminCommand(), WriteLogToDb(), if(), TryInvokeCommand()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, Perpetuum.EntityFramework, DefinitionConfig(), if(), ToDictionary()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), Perpetuum.Services.ProductionEngine, ProductionComponent(), Init(), ItemResearchLevelFilter()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.33
Nodes (6): LoggersModule.cs, ChannelLogger(), LoggersModule, Perpetuum.Bootstrapper.Modules, LoggerCache(), Load()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetOrThrow(), Container, Perpetuum.Containers, GetContainersWithItems(), return()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), CheckResult(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, FindClosestWalkable()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, SendRobotTemplateList(), HandleRequest(), RobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnAreaUpdated(), Layer(), OnUpdating(), OnUpdated(), for()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, StopProcess(), catch(), if(), ProcessManager(), foreach()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, Perpetuum.Host.Requests, RequestHandlerProfiler(), HandleRequest()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Characters, CharacterNickHistory

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, for(), if(), return(), GetNames(), ToEnumerable()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), WithinRangeOfNPCBase()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, ApplyFilter(), CanRefresh(), if(), foreach(), OnOrderTypeFilterChanged()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionStructureTarget(), Visit_MissionTargetProduction(), Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionTarget()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), OnStateChanged(), Perpetuum.Modules.EffectModules, CanApplyEffect(), AcceptVisitor()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, SetCredit(), GetCredit(), Perpetuum.Accounting.Characters, CharacterCreditService

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), using(), SelectActiveRobot(), Perpetuum.RequestHandlers

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentDelete

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, AcceptVisitor(), ArtifactScannerAmmo(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, HandleRequest(), SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntryDelete(), if(), HandleRequest()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, GetRifts, if(), HandleRequest()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, Perpetuum.Services.Sparks, GetAllBySparkID(), foreach()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, CharacterSetAvatar, Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, StandingList(), if(), HandleRequest()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, PublishCommittedState(), RestoreFromDatabase(), if(), lock(), EPBonusEventService()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, GetTargetsByPosition(), ApplyFieldEffect(), if(), FieldReactorStabilizerEffectGenerator(), AddProperty()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Create(), EntityFactory(), Perpetuum.EntityFramework, if()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, if(), catch(), Dispose(), PlayerMoveCheckQueue(), PlayerMoveChecker()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), GiftOpen(), Perpetuum.RequestHandlers, using()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, CachedRobotTemplateReader(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, Perpetuum.Common.Loggers.Transaction, TransactionLogEvent, Builder(), TransactionLogEventBuilder()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), for(), CheckSlope(), SlopeLayer(), UpdateSlope()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, ArtifactLoot(), GetLootItemBuilder(), Perpetuum.Zones.Artifacts

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Perpetuum.Services.Channels.ChatCommands, Create()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadAutoMarketRowsAsync(), var(), LoadCategoryRowsAsync()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, HandleRequest(), ProductionReprocess(), Perpetuum.RequestHandlers.Production, using()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToDictionary(), ToString(), ExtensionInfo()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PveRiftSpawnPositionFinder(), RiftManager(), FindSpawnPosition(), PvpRiftSpawnPositionFinder(), SpawnRift()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, using(), IntrusionSiteSetEffectBonus, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, using(), MarketTaxChange, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, if(), using(), Init(), RecalculatePricesAndRenewOrders(), catch()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, if(), foreach(), WriteMiningLogToSql(), MiningLogHandler()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, HandleRequest(), MtProductPriceList()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultList

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), GetEnums, Perpetuum.RequestHandlers

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SiegeItem(), SpecimenProcessingSAP(), SendProgressToPlayer()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), MissionArtifactReader(), Perpetuum.Zones.Artifacts.Repositories

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect(), AcceptVisitor()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Perpetuum, Find()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), DefaultItemPropertyModifiers(), Perpetuum.Items

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, if(), SetupEffect(), OnApplyingEffect(), EffectModule()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TeleportQueryWorldChannels

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, if(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, HandleRequest(), ZoneDebugLOS, Perpetuum.RequestHandlers

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), foreach(), FleeAI(), if()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), ZoneRemoveObject(), Perpetuum.RequestHandlers

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, GetJoinChannelData(), foreach(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, ToArea(), Position(), Contains(), Diagonal()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, MissionListAgents(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, ToDictionary(), Perpetuum.Services.Standing, StandingLogEntry

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds, HandleRequest()

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MassMailNewCount

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), ToDictionary(), GetCapacityInfo()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, Log(), ILogger

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, ConvertTo(), IConvertible

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, return(), if(), Perpetuum

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), Perpetuum.RequestHandlers, ProximityProbeList()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete(), HandleRequest()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinList()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Exit(), AnonymousState(), Enter()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelBan()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), Perpetuum.Zones, SendPackets()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, foreach(), if(), AddChassisBonusAsync(), AddRobotTemplateMergeAsync()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), ChannelRemoveBan(), Perpetuum.RequestHandlers.Channels

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, GetTargets(), NoxEffect

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, StandingHistory(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkTeleportList()

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, SystemInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, SignIn(), LoadAccount()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, HandleRequest(), ReloadStandingForCharacter(), Perpetuum.RequestHandlers.Standings

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Get(), Contains(), Perpetuum.Services.Sessions

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetCPRGFromLineQuery()

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, DataRecordStepper(), IDataRecordStepper

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Load(), ZoneRequestHandlersModule, Perpetuum.Bootstrapper.Modules

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), Perpetuum.Services.Looting, PinToString()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, HandleRequest(), TeleportList(), Perpetuum.RequestHandlers

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, Perpetuum.Host.Requests, IZoneRequest

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), Perpetuum, IArgument

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode, HandleRequest()

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, ZoneListPresences, HandleRequest()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetQueueInfo

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, OnAction(), AcceptVisitor(), AddProperty()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), AutoMarketRawMaterialsView()

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), catch(), OnPropertyChanged(), TryAdd()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, CharacterSetHomeBase, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, Commands(), GetCommandByText()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, if(), RequiresGameRootFactAttribute(), Perpetuum.Tests.Integration.Infrastructure

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), if(), Perpetuum.AdminTool.Entities, while()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), FreshNewsCount, Perpetuum.RequestHandlers

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, Perpetuum.Units, GetLineOfSight()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, RechargeCore(), ICoreRecharger, Perpetuum.Units

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog(), HandleRequest()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), Init(), Perpetuum.Robots.EquipmentSets, GetThresholds()

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), return(), ToInsertString(), Perpetuum

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, GetDeployerItemDefinition(), ItemDeployerHelper(), Perpetuum.Deployers

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot(), if()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarRentPrice

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, MailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), IArtifactGenerator

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, NullLogger, Log(), Perpetuum.Log.Loggers

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), Perpetuum.Services.TechTree, ToDictionary()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, CombatLogHelper(), Perpetuum.Zones.CombatLogs, GetUnitInfo()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, catch(), Perpetuum.AdminTool.Data, return()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, if(), TryGetPlayer(), GetPlayerByCharacterId(), GetPrimaryLockedTileOrThrow()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, VisitUnitLock(), BuildPacket(), VisitLock(), Perpetuum.Zones.Locking

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.40
Nodes (5): Behavior.cs, NeutralBehavior(), PassiveBehavior(), RemoteControlledDroneBehavior(), Behavior()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, CharacterProfile, ToDictionary()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, HandleRequest(), SignInRequestHandler(), Perpetuum.RequestHandlers, LoadAccount()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), Perpetuum.Accounting.Characters, SetCharacter()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, IEntityVisitor, Perpetuum.EntityFramework, Visit()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), NotOfTypeHolder(), if(), GetEnumerator()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, Perpetuum.Groups.Gangs, IsMember(), if()

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), Perpetuum.Network, IsSilentForLongerThan(), ConnectionActivity()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, HandleRequest(), CorporationDocumentUnmonitor, Perpetuum.RequestHandlers.Corporations

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect, OnRemoved(), Perpetuum.Zones.Effects

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), CorporationListApplications, Perpetuum.RequestHandlers.Corporations

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, EffectInfo(), ToDictionary(), Perpetuum.Zones.Effects

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRetreatProperty()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), ILogEventFormatter, Perpetuum.Log

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), ISelector, Perpetuum.Selectors

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, ProductionReprocessQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, MarketGetMyItems(), HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Beam.cs, CreateBeams(), CreateDebugBeam(), if(), CreateBeam()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, IFlockConfigurationRepository, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, CountPlants()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, GetSuppliedItem(), foreach(), if(), ItemSupply()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): IPathFindService.cs, IPathFindService.cs, EnqueuePathFinding(), IPathFindService, Perpetuum.Services.PathFind

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, BuildCommand(), Perpetuum.Accounting

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, catch(), TestOne(), Perpetuum.Services.MissionEngine, for()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, if(), foreach(), Perpetuum

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Perpetuum.EntityFramework, Clear()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), GetResearchLevel(), if(), foreach()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Add(), GetRandom(), Perpetuum.Collections, WeightedCollection

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitterUnit

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, CharacterForceDeselect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), if(), ProductionDataAccess(), GetDecalibration()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, EntityEnvironmentDescription, ToDictionary(), Perpetuum.Zones.Environments

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, Perpetuum.Units, if()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Update(), Reset(), if()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), if(), GetFromStructure(), GetWithItems()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), DrawResultOnBitmap(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneUpdateStructure

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode(), Execute()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, ZoneSetQueueLength, HandleRequest()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, ToDictionary(), SparkTeleport

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketTaxLogList

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, ISparkExtensionsReader, GetAllBySparkID()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), _onCompleted(), Create(), _onRollback()

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, foreach(), Perpetuum.Data, if()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationGetReputation()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfo

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, CorporationCancelLeave(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), FreeRoamingPathFinder(), if(), catch()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), Perpetuum.RequestHandlers, GetMyHighScores()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, Perpetuum.Zones.NpcSystem.Presences, GetByPresence()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence(), IRandomFlockSelector

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), if(), ReturnToHomePosition(), AttackCombatDroneAI()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), foreach(), catch(), OnIsLoadingChanged()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, ConvertTo(), ToDictionary(), CorporationApplication(), GetAllByCorporation()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), Perpetuum.Items, CalculateValue()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, Perpetuum.RequestHandlers.Zone, ZoneMoveUnit(), HandleRequest()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew(), HandleRequest()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockKill

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.40
Nodes (5): SupportRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), MarketTaxChangeLogEvent(), Perpetuum.Services.MarketEngine

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.40
Nodes (5): FakeSessionManager.cs, Contains(), Add(), Get(), Perpetuum.Tests.Fakes.Sessions

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, TriggerMissionStructure, HandleRequest()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, PseudoThreatManager(), lock(), foreach(), CleanExpiredThreats()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, HandleRequest(), CorporationBulletinStart(), Perpetuum.RequestHandlers.Corporations

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, MarketItemList(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices(), HandleRequest()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, ChannelSetPassword(), HandleRequest()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Update(), Perpetuum.Zones.Terrains, Stop(), Factory()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, RequestHandlersModule, Load()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, HandleRequest(), CorporationDocumentList, Perpetuum.RequestHandlers.Corporations

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, HandleRequest(), CorporationGetMyInfo, Perpetuum.RequestHandlers.Corporations

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, EntityAttributeFlags(), Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketCreateGammaPlasmaOrders()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, CharacterSettingsSet, HandleRequest()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), AddToDictionary(), Perpetuum.Zones.PBS, ICorePumpHandler

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), if(), Perpetuum.Zones.PBS, ConsumeAmmo()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, using(), Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): EngineeringRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules.RemoteControl, if()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Combine(), Perpetuum.Items.Extensions

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), if(), CheckAccess(), ContainerAccessChecker()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, StringEqualsNullSafe(), ComputeChanges(), ComputeDeleteChanges(), Perpetuum.AdminTool.Editing

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ChangeSessionPassword()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, IZoneUnitReader, GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneEntityChangeState

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, InsurancePrice, ToDictionary()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, CreateHighScoreFromRecord(), if(), SendHighScoreToPlayer(), HighScore()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterDeselect()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, Perpetuum.Network, OnProcessReceivedRawData(), OnProcessOutputPacketData(), for()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, if(), Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Paint(), Perpetuum.Items

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, GetStandingForDefaultAlliances(), HandleRequest()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Load(), ChannelTypesModule, Perpetuum.Bootstrapper.Modules

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Build(), Perpetuum.Builders

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetNote

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), foreach(), HarvestLogHandler(), WriteHarvestLogToSql()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), Perpetuum.Zones.Intrusion, SAPInfo()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Build(), StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, RawSqlChange()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), Perpetuum.Zones.Artifacts.Scanners, IArtifactScanner

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, Perpetuum.RequestHandlers.Trades, TradeCancel(), HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, if(), Perpetuum.Modules, Init(), GetModifiers()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, Perpetuum.Services.Social, SendOnlineStateToFriends(), FilterWhoBlockedMe()

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, CorporationHangarListOnBase, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, DeselectCharacter(), HasFreeSlot()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, Build(), UnitUpdatePacketBuilder()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): Chat.cs, catch(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.40
Nodes (5): Effect.cs, foreach(), Effect(), if(), OnRemoved()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, HandleRequest(), AllianceGetMyInfo, Perpetuum.RequestHandlers

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), CharacterGetZoneInfo, Perpetuum.RequestHandlers.Characters

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), foreach(), catch(), SetStatus()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, NormalRoamingPathFinder(), if(), Node(), return()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer(), CreateDeployableItem()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, IPBSEventHandler, HandlePBSEvent()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), DoSummon(), SetStartCore(), if()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, GetOrThrow(), Build(), Perpetuum.Robots, Robot

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, DeleteById(), IFittingPresetRepository, Perpetuum.Robots.Fitting

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.40
Nodes (5): IndustrialRemoteControllerModule.cs, CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect(), if()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), AllianceDescription, Perpetuum.Groups.Alliances

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, IntrusionSetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), IProductionDataAccess, Perpetuum.Services.ProductionEngine

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningAmmo(), if(), MiningCycleTimeModifierProperty()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetContainer(), SetCorporation()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Add(), GetEnumerator(), Remove()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarLogList, HandleRequest()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionLog()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, DefaultLogEventFormatter, Format(), Perpetuum.Log.Formatters, switch()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), DeleteById(), CreateRobotFittingPresetFromRecord(), GetAll()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, GetNext(), Perpetuum.Selectors, ModuloBasedSelector()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), Perpetuum.Services.MarketEngine, IMarketRobotPriceWriter

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, ChannelGetBannedMembers(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGlobalMute

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, if(), IsHostile(), IsCommandBotPrimaryLock(), CombatDrone()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoSelectNpcsFromPool(), CreateAndAddFlock(), if(), DoStrictDefinitionFlocks()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, if(), OnAction(), GetProbability(), OnTargetScanned()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, if(), GetEpForNpc()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), Perpetuum, GetCallStack()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, Perpetuum.Units, UnitOptionalProperty(), PropertyOnPropertyChanged()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentRunning

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog, HandleRequest()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), foreach(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, AlarmStart, HandleRequest()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, CharacterSetCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), Extension(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), HandleRequest_old()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, WriteLog(), ToInactiveAI(), Exit(), AttackHostile()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, CorporationNameHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Perpetuum.Tests.Infrastructure, Dispose()

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, The_cache_reload_runs_outside_any_transaction(), The_recalculation_runs_inside_a_transaction(), Perpetuum.Tests.Regression, Both_statements_run_and_in_order()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultCorporations()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, ToDictionary(), GetTradeInfo(), Perpetuum.Services.Trading

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, TechTreeGroupInfo, ToDictionary()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), IArtifactLootGenerator

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), CreateUpdatePacket(), getWeatherState(), Perpetuum.Services.Weather

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), ILoggerCache, Perpetuum

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, ToDictionary(), Perpetuum.Zones.PunchBags

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, VolunteerCEOService(), GetExpiredVolunteers(), SendVolunteerStatusToMembers(), if()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), AccountList(), Perpetuum.RequestHandlers

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, GetNextID(), Perpetuum.IDGenerators

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadAllPackagesAsync(), LoadPackageItemsAsync(), LoadSeasonUsageAsync()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, InitSelector(), Update(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), foreach(), NotifyClient(), SetPauseInFacility()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), using(), EconomyRepository(), if()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, while(), Perpetuum, if()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IntIDGenerator()

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): Terrain.cs, GetMaterialLayer(), GetLayerByType(), Terrain, Perpetuum.Zones.Terrains

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationMember

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery()

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), ExecuteAsync(), Perpetuum.AdminTool.Editing

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, RawSqlChange(), ToSql()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, EntityEnvironmentDescription(), Perpetuum.Zones.Environments, LoadEnvironmentSql(), ConvertTilesToList()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, ProductionSetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, GetNominalExtensionPoints(), Perpetuum.Services.ExtensionService, ExtensionPoints

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, OnGathererMaterial(), foreach(), GenerateHeat(), using()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, HandleRequest(), AccountEpForActivityHistory(), Perpetuum.RequestHandlers

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, if(), NewItemRepository(), using(), while()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, ItemCount(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint, ToDictionary()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Stop(), Update(), if(), Perpetuum.Host

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyMoneySupplyViewModel()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnAction(), switch(), OnRepair()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, foreach(), OnIsLoadingChanged(), OnPropertyChanged(), TotalOut()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), if(), foreach(), TransferCredit()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Perpetuum.Services.RiftSystem, Update()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, GetAvailablePoints(), UpdatePoints(), Perpetuum.Services.TechTree, AddAvailablePointsToDictionary()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, ICombatLogSaver, Save()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, EnqueueAccount(), ILoginQueueService

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkList()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Sparks

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, if(), SendMail(), MailEventReport(), SendWelcomeMail()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownState()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, foreach(), DeliverMissionByTargetList(), LookUpContainerForMissionDeliverItems(), if()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), SocialFriendRequest, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, ToString(), Perpetuum.Collections.Spatial, Cell()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCleanObstacleBlocking

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), CorporationVoteList, Perpetuum.RequestHandlers.Corporations

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Perpetuum.Collections.Spatial, Remove(), QuadTreeItem()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), foreach(), Perpetuum.Zones

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, OnAction(), SiegeHackModule()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, Perpetuum.Modules, if(), CreateAndConfigureRcu(), SetupEffect()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), CalculateArmorByPercentage(), OnPropertyChanging()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties, ArmorMaxProperty()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, IsPresenceInSpawningState(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, Update()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), if(), MineralDistance(), MineralExtractor()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketListFacilities()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, HandleRequest(), ProductionComponentsList(), Perpetuum.RequestHandlers.Production

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, foreach(), CreateSparkFromRecord(), Perpetuum.Services.Sparks, Get()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Dispose(), Log(), BufferedLogger()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, SetMaxUserCount(), HandleRequest()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), CalculateValue(), AddProperty(), Perpetuum.Zones.Scanning.Ammos

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): FakeAccountRepository.cs, GetAccessLevel(), Get(), GetAll(), Delete()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, Clear(), OnPropertyChanging(), if()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, catch(), OnCommited(), Perpetuum.Data, if()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): Observer.cs, OnDispose(), OnNext(), OnCompleted(), Create()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, DeclareIdVar(), IfNotExistsInsert(), Perpetuum.AdminTool.Export

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, ExplosionRadiusProperty(), if(), AddProperty(), MissileWeaponModule()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetBuildings

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, return(), SetWithAbsoluteExpiration(), if(), Set()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, ZonePBSTest, HandleRequest()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, DeleteMineralNode(), Execute(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, DrawRamp(), for(), foreach(), if()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, foreach(), GetArtifacts(), switch()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), GetCommands, Perpetuum.RequestHandlers

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, for(), return()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, if(), VolunteerCEORepository(), PerpetuumException(), GetAll()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, if(), Perpetuum.Items.Templates, foreach(), OnBuild()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, foreach(), if(), GetZone(), ContainsZone()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, IUsableItem, Perpetuum.Zones, UseItem()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, Perpetuum.RequestHandlers.Markets, MarketGetState(), HandleRequest()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices, HandleRequest()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, if(), SendStateToClient()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Perpetuum.Host.Requests, Request

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, ChannelTalk(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), SelectOptimalLockIndustrialTargetFor(), if(), OnUnitTileChanged()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), UseItem

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), NotImplementedException(), GetNextPresence(), for()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, HandleRequest(), Perpetuum.RequestHandlers

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, ProductionCPRGInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), PerpetuumException()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationApply()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, ToDictionary(), Perpetuum.Accounting, EpForActivityLogEvent()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinEntry(), HandleRequest()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, Perpetuum.RequestHandlers, AccountGetTransactionHistory(), HandleRequest()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), CharacterCorporationHistory

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), Perpetuum.Services.ProductionEngine, NextRoundProduction()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, CreateNewCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Characters, _characterFactory()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, CharacterClearHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), MissionReloadCache(), Perpetuum.RequestHandlers.Missions

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionListRunning()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, Create(), Build(), foreach()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineList()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), BuildConstructionAmmoLoot(), return(), GetByLevel()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): Hostile.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, AddThreat(), CompareTo(), return()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), LockHostile(), IsHostile()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, ToString(), IndustrialValue(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, AddIndustrialValue(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, CompareTo()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, ToMaterialType(), GetName(), Perpetuum.Zones.Terrains.Materials

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, OnUpdating(), for(), Perpetuum.Zones.Terrains, if()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), Perpetuum.AdminTool.Entities, CategoryFlagsNode, ParentOf()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, GiveExtensionPointsToAccounts(), foreach(), InformAffectedCharacters(), if()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, DeleteByID(), IRobotTemplateRepository

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnValidate(), OnBuild(), Perpetuum.Items.Templates, Create()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), if(), OnValidate(), OnBuild()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), IPendingChange, Perpetuum.AdminTool.Editing

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), CleanUpPayingCustomersService, Perpetuum.Services.ExtensionService

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): IntRange.cs, Perpetuum, GetHashCode(), if(), return()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MtProductsModule

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationLogHistory

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory(), HandleRequest()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), Perpetuum.Services.ProductionEngine, ToDictionary()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeInfo()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ProductionRefreshInfo, ToString()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), PerpetuumException()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, CorporationAlias(), ToDictionary()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), for(), CollectEnvironmentFromPosition(), if()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Perpetuum.Zones.Beams, Build()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), if(), Perpetuum.Services.ProductionEngine, Factory()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), if(), return(), EndMassProduction()

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): PathFindInfo.cs, PathFindInfo.cs, PathFindInfo(), Perpetuum.Services.PathFind, HomePathFindInfo()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, CloneExtendedData, public()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, ITrainingRewardRepository, GetAllRewards(), Perpetuum.Zones.Training.Reward

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMultiQuery()

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), using(), PerpetuumException()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, Perpetuum.RequestHandlers, GetEffects(), HandleRequest()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): StaleOnlineFlags.cs, StaleOnlineFlags.cs, ClearForAccount(), if(), Perpetuum.Services.Sessions

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, ProductionGetInsurance, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), LoadChassisBonusesAsync(), RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), Perpetuum, return()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), Perpetuum.Accounting, AccountTransactionLogEvent()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, ProcessCreditPayments(), if(), AccountCreditHandler(), ProcessCreditQueue()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, MissionsModule

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), DrawEntriesOnBitmap(), if(), foreach()

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), foreach(), Perpetuum.Zones.Movements, Start()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Build(), Perpetuum.Zones.Locking.Locks

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GenerateArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, GetAccountsWithCharacters()

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, DetectionStrengthProperty(), CalculateValue()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), PbsModule, Perpetuum.Bootstrapper.Modules

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages, ToString()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, EntityPickItem, Perpetuum.AdminTool.Common

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, TryGetPropertyModifier(), Perpetuum.Items, GetPropertyModifier()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, ConvertFromString(), if(), WriteEnvironmentToSql()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), if(), OnBalanceUpdating()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, IsOnline(), GetByAccount(), GetByCharacter()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, Perpetuum.Zones.Artifacts.Scanners, ArtifactScanResult

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, Decompress(), fixed()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, RandomFlockInfo, Perpetuum.Zones.NpcSystem.Presences

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), if(), RepathToTarget()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), Perpetuum.Comparers, GetHashCode()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, switch(), if(), ZoneMissionInProgress()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, catch(), foreach(), OnIsLoadingChanged()

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), foreach(), if()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), CheckDeploymentAndThrow(), if()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): HunterRemoteControllerModule.cs, Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), SendPacketToGang(), if()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), Multiply(), if()

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, HandleRequest(), PBSGetNetwork, Perpetuum.RequestHandlers.Zone.PBS

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), Perpetuum.Modules, AcceptVisitor()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), ProcessDecorator(), Update()

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, DatabaseCollection, Perpetuum.Tests.Integration.Infrastructure

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), DoConstruct(), ConstructionModule()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), TechTreeUnlock(), PerpetuumException()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), ProductionDescription(), if()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), if(), for()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, Perpetuum.Tests.Infrastructure, PerpetuumStaticsCollection

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), PerpetuumException(), using()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), RobotTemplateUpdate(), if()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, Perpetuum.Zones.Artifacts.Scanners, if(), CreateArtifactScanner()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, if(), ArtifactSpawnRate(), PersistentArtifactGenerator()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, if(), GetHashCode()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, Perpetuum.AdminTool.Common, ZoneSpawnPickItem

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), if()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Markets

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), if(), ModuleProperty()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, if(), ItemPropertyModifier(), InterlockedAddWithOverflowCheck()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator, Generate()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, SilentFor(), if(), while()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, SensorBoosterModule(), OnApplyingEffect(), AddProperty()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), if(), ScorcherModule()

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, SensorDampenerModule(), if(), AddProperty()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), RefreshAvailableMaterials(), if()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo(), Perpetuum.AdminTool.NewItem

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): IntRange.cs, IntRange(), Equals(), ToString()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, CorporationSetInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, if(), OnIndustrialValueUpdated(), IndustrialTarget()

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), if(), foreach()

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), OnPropertyChanged(), catch()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): SentryTurretRetreatAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), Enter()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), return(), HybridRobotBuilder()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, TimeRange(), Equals(), if()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, LoadPresencePicksAsync(), while(), FlockRepository()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), Visit(), ContainerFinder()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, GameTimeService(), RefreshCurrentDayTime(), SendDayTimeNotification()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), Equals(), New()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), if(), foreach()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), CreateStateMessageBuilder(), RelayStateService()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, foreach(), if(), ReprocessSessionMember()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitMineralLayer(), VisitLayer(), VisitOreLayer()

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), if(), LoadFromDb()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, Perpetuum.Accounting, GetProductInfos(), GetByAccountTransactionType()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, HandleRequest(), PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, Update(), SupportModuleActivator()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), if(), EnvironmentalEffectHandler()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, CharacterCreate(), PerpetuumException(), if()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, HandleRequest(), NPCCheckCondition, Perpetuum.RequestHandlers.Zone

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), OnUpdated(), if()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), BaseReown(), if()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, Perpetuum.Zones.NpcSystem.Presences, GetPresenceOrThrow()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, WriteToStream(), TryGetOptionalPropertiesForLooting(), Perpetuum.Units

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), GetAll(), SparkRepository()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), TerraformableAltitude(), BarrierInfo()

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels, SendNewPlayerTutorialMessage()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), Perpetuum.Services.ExtensionService, foreach()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, if(), QuadTree(), Add()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): ServerWideEpBonusRepository.cs, ClearExpired(), if(), Read()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), MissionFilter(), foreach()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, CreateAndJoinChannel(), GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), if(), ToAggressorAI()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, SteamListAccounts(), CreateNewSteamAccount(), if()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), catch(), if()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, EnlistVolatile(), action(), OnCompleted()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), foreach(), TranslationStore()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), for(), while()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, Dispose(), AddError()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), if(), WriteLog()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), WriteLog(), EscortCombatDroneAI()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, RobotChassis(), Perpetuum.Robots

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetHomePosition(), GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), RebuildAvailableFields(), if()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, ExtensionRemoveLevel(), foreach(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, if(), PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, PickAttributeInventory_Click(), PickAttributeLeg_Click(), if()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), OnRemoveStatClick(), if()

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.50
Nodes (4): SocketExtensions.cs, catch(), if(), Perpetuum.Network

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), Perpetuum.Zones.RemoteControl, AcceptVisitor()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Perpetuum.AdminTool.Editing, foreach(), Build()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), MineralScanResultBuilder(), if()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, Equals(), RemoteChannelEventHandler()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, IHostStateService, Perpetuum.Host

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, if(), catch(), ReloadAsync()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, UpdateHighScoreAsync(), Perpetuum.Services.HighScores

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): FakeSessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): IPathFindInfo.cs, IPathFindInfo.cs, Perpetuum.Services.PathFind, IPathFindInfo

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), SaveLayer(), IntervalLayerSaver()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), CharacterSelect(), PerpetuumException()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), if(), GetTargetsByPosition()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), IsInLineOfSight(), if()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): SentryTurret.cs, if(), IsHostile(), SentryTurret()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), EXISTS(), new()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), Coin(), CreateUniversalCoin()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, if(), for(), RandomWalkableAroundPositionFinder()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, OnError(), WebberModule(), if()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, if(), Equals(), GenxyString()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): Logger.cs, Log(), Warning(), Info()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), CalculateValue()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, if(), SendAmmoUpdatePacketToPlayer(), SetAmmo()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), Create(), RobotInventoryTemplate()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), foreach(), RobotComponentTemplate()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, Perpetuum.AdminTool.Economy, OnParamValueChanged()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, ToDictionary(), if(), DynamicCalibrationProgram()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, Equals(), if(), ItemInfo()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, if(), Select(), CorporationData()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, ActivityEvent(), Perpetuum.Services.Seasons

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, if(), foreach(), RobotTemplate()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, Perpetuum.Groups.Gangs, foreach(), Build()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), AddReactorInfo(), PBSReactor()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, SetMemberPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, InsurancePriceRow, Perpetuum.AdminTool.Economy

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), ItemHelper(), return()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), if(), CorporationHandler()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, ICharacterWallet, Perpetuum.Accounting.Characters

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), CheckDeploymentAndThrow(), MobileWorldTeleport()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, GetByName(), Perpetuum.Items.Templates

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, Perpetuum.Items.Templates, RobotTemplateRelation

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), if(), CellCoord()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityServices, IEntityFactory

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): Transactional.cs, if(), Enlist(), InDoubt()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), foreach(), if()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, foreach(), Build()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), catch(), if()

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), RiftsModule

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, StationaryIdleAI(), if(), ToAggressorAI()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, if(), WriteLog(), RetreatIndustrialDroneAI()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SendMessageToAll(), SeasonRepository(), if()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, ToGatheringIndustrialDroneAI(), if(), GuardIndustrialDroneAI()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, EscortIndustrialDroneAI(), WriteLog(), if()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), Get(), if()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, AutoMarketOrderData(), Perpetuum.AdminTool.AutoMarket

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), if(), foreach()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), if(), UpdateUnitVisibility()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, NullCoreRecharger, Perpetuum.Units

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), if(), SendStandingToDefaultCorps()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, ExcavatorModule(), SetupEffect()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, if(), HarvestingAmountModifierProperty(), AddEffectModifier()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, AccountWalletFactory(), Perpetuum.Accounting

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Update(), Perpetuum.Zones.Movements

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), ActiveAI(), foreach()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), if(), ItemShopEntry()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, Fix(), RandomIDGenerator

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), CorePumpHandler(), if()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), AppendPartStats(), foreach()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, Perpetuum, CorporationConfiguration

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, TechTreeNode(), Equals(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, NpcStateAnnouncer(), if(), WriteNPCStateAnnouncerLog()

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, if(), Perpetuum.Zones.Teleporting, CreateDeployableItem()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), LockPacketBuilder(), AppendTo()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerEventArgs(), SensorJammerModule(), if()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, TryLoad(), catch(), Perpetuum.Tests.Integration.Infrastructure

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): Lock.cs, Equals(), if(), OnChanged()

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitUnitLock(), VisitTerrainLock()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, NullGenerator

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, BuildInsert(), RawSqlChange(), if()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), OnFlushing(), Flush()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), if(), ExtensionResetCharacter()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, CharacterSocialExtensions.cs, Perpetuum.Services.Social

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, Perpetuum.Reactive, ObservableExtensions.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, ChannelType.cs, Perpetuum.Services.Channels

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): SentryTurretRetreatAI.cs, if(), SentryTurretRetreatAI()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, RemoteChannel(), if()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2460 - "Entity (Community 2460)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonServiceLocator.cs, SeasonServiceLocator.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, LogReimbursement(), ReimburseItemRequestHandler()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2558 - "Entity (Community 2558)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2557 - "Entity (Community 2557)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, PinSlot.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2551 - "Entity (Community 2551)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, Position(), if()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules.Weapons, DamageType.cs, DamageType.cs

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, ServerMessageType.cs, ServerMessageType.cs

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, UpdatePacketControl.cs, Perpetuum.Units

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): SupportRemoteControllerModule.cs, SupportRemoteControllerModule(), AddProperty()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, FixIDGenerator(), GetNextID()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, if(), using()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2578 - "Entity (Community 2578)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, TeleportConnectColumns(), ConnectColumns()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2631 - "Entity (Community 2631)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, if(), CreateExceptionString()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, Perpetuum.Zones.NpcSystem, NpcSpecialType.cs

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, MessageConstants.cs, Perpetuum

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, Perpetuum.Zones, ZoneCommand.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, if(), RemoteSpawningFlock()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, MtProductHelper(), GetAllProducts()

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationRole.cs, CorporationRole.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, Perpetuum.ExportedTypes, EffectCategory.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): TierType.cs, TierType.cs, Perpetuum.ExportedTypes

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, Perpetuum.ExportedTypes, TechTreeGroup.cs

### Community 2712 - "Entity (Community 2712)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2709 - "Entity (Community 2709)"
Cohesion: 0.67
Nodes (3): LoggersModule.cs, return(), if()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, Perpetuum.Services.Channels, ChannelMemberRole.cs

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): SocketExtensions.cs, checked(), SetKeepAlive()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, if(), StaticExpiringFlock()

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, Perpetuum.Services.Channels, ChannelCommand.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule(), AddProperty()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSEnergyState.cs, PBSEnergyState.cs

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): Scanner.Npc.cs, if(), SendNpcScanDoodle()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): HunterRemoteControllerModule.cs, HunterRemoteControllerModule(), AddProperty()

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, if(), AggressorAI()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2723 - "Entity (Community 2723)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2727 - "Entity (Community 2727)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, Perpetuum.Groups.Corporations, CorporationDocumentType.cs

### Community 2724 - "Entity (Community 2724)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2726 - "Entity (Community 2726)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, AddProperty(), DreadnoughtModule()

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2716 - "Entity (Community 2716)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, Create(), MineralNodeGeneratorFactory()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, ExtensionBuyForPoints(), if()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2531 - "Entity (Community 2531)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs, PresenceType.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainCondition.cs, TerrainCondition.cs

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, ZoneSaveLayer(), SaveZoneLayers()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Beams, BeamState.cs, BeamState.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, Equals(), ZoneEffect()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, CategoryFlags.cs, CategoryFlags.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2480 - "Entity (Community 2480)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2478 - "Entity (Community 2478)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, Perpetuum.Units, UnitDataType.cs

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking.Locks, TerraformDirection.cs, TerraformDirection.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2543 - "Entity (Community 2543)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): TurretType.cs, TurretType.cs, Perpetuum.Zones.RemoteControl

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2651 - "File (Community 2651)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): EngineeringRemoteControllerModule.cs, EngineeringRemoteControllerModule(), AddProperty()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Alliances, AllianceRole.cs, AllianceRole.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common, GenxyVersion.cs, GenxyVersion.cs

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, Perpetuum.GenXY, GenxyToken.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, Issue039InsuranceTransactionTests(), InvokeRefresh()

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2648 - "Entity (Community 2648)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, ModulePropertyModifiersReader(), foreach()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): StaleOnlineFlagCensusTests.cs, StaleOnlineFlagCensus(), StaleOnlineFlagCensusTests()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, AccountTransactionType.cs, Perpetuum.Accounting

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2737 - "File (Community 2737)"
Cohesion: 1.00
Nodes (2): LogType.cs, Perpetuum.Log

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): StreamExtensions.cs, if()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2742 - "Entity (Community 2742)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2743 - "Entity (Community 2743)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2744 - "Entity (Community 2744)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

