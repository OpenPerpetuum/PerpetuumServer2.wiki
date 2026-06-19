# Graph Report - src  (2026-06-19)

## Summary
- 20469 nodes · 34564 edges · 2700 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `LootItemRepository` - 3 edges
2. `SetItemName` - 3 edges
3. `ListContainer` - 3 edges
4. `TrashItems` - 3 edges
5. `SeasonRepository` - 3 edges
6. `PackItems` - 3 edges
7. `ILootItemRepository` - 3 edges
8. `RelocateItems` - 3 edges
9. `UnstackAmount` - 3 edges
10. `UnpackItems` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, ListRelics(), ListAllPlayersInZone(), GiveItem(), GetWeather(), ZoneAddBlockingToLockedTiles(), UnSecure(), RelayClosed() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, OnEquipChange(), OnEnterZone(), OnTileChanged(), OnRemovedFromZone(), Perpetuum.Units, OnUpdated() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedItems(), AddToSelectedArtifacts(), AddToSelectedPlantMinerals(), AddToSelectedMinerals(), CalculateEp(), AdvanceTargetOrder(), AddToSelectedTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, CheckLearnedExtension(), AddToWallet(), AddExtensionPointsBoostAndLog(), CheckPrivilegedTransactionsAndThrowIfFailed(), CheckNickAndThrowIfFailed(), CorporationWallet(), CompareTo() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, OnUnitBroadcastPacket(), OnRemovedFromZone(), OnTileChanged(), OnBroadcastPacket(), OnAggression(), OnLockStateChanged(), OnLockError() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, UseSwitchRandomTarget(), TryGetResearchableItemFromResearchTarget(), TryScaleByTypeOrCopyPrimaryQuantity(), AcceptVisitor(), CopyQuantityFromPrimaryLinkOrScaleAsNpc(), CheckPrimaryQuantityAndThrow() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, CorporationLoggerFactory(), CheckMaxMemberCountAndThrowIfFailed(), GetCharacterMembers(), GetBoardMembersCount(), GetByName(), GetCorporationHistory() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, using(), Update(), SetType(), TakeLoots(), SendPacketToLooters() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, catch(), AlarmSwitchZoneTarget(), CanHandleMissionEvent(), DrillMineralEventInfo(), CreateSubmitItemEventInfo(), FindArtifactZoneTarget() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, Decode(), DateTime(), Area(), GenxyReader(), for(), ParseEscapedString() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, AccountManager(), AddExtensionPointsBoostAndLog(), AddExtensionPoints(), AccountTransactionLogEvent(), CalculateBoostedExtensionPoint(), AddExtensionPointWithBoosting() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, TerrainUpdateNotifier(), switch(), Start(), Stop(), SendTerrainData(), ResetLogoutTimer(), SendBeamIfVisible() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, FetchItemMissionTarget(), DrillMineralRandomTarget(), FindArtifactRandomTarget(), FindArtifactMissionTarget(), FetchItemRandomTarget(), HarvestPlantRandomTarget() (+37 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, Update(), Stop(), TryGetInvite(), GetCorporationNameByMember(), FinishLeave(), GetAllRoles() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, RandomMissionTarget(), ProcessQuantityOrSkip(), ProcessSecondaryQuantity(), ProcessPrimaryQuantityAsNpc(), SelectRandomMissionStructure(), SearchForMinimalAmountOfStructures(), SearchForPossibleSpots() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, GetFacilityPoint(), GetAdditiveComponentForPoints(), GetFacilityInfo(), GetAdditiveComponentForTime(), return(), ProcessInfo() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, ValidatePBSDockingBasePlacement(), TryMovePlayerOutOfRadius(), ValidateExpiringPBSDockingBasePlacement(), UpdateWeightToSql(), GetPBSObjectDefinitionFromCapsule(), GetNodeDefinitionByCapsule(), GetPBSLog() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): Outpost.cs, AcceptVisitor(), GetDockingRightsStabilityLimit(), ClearSiteMessage(), GetDockingRightsLog(), GetFacilityLevelFromStack(), GetEffectBonusStabilityThreshold(), GetIntrusionCorporationLog() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, AbortProductionsForOneCharacter(), CheckTargetDefinitionAndThrowIfFailed(), CalculateEp(), ScaleComponentsAmount(), ResearchItem(), return(), PrototypeQuery() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, WriteSuccessInfo(), ToDictionary(), ToString(), WriteMissionTargetToSql(), AdvanceTarget_KillDefinition_IncreaseOnly(), AdvanceTarget_LockUnit(), AdvanceTarget_KillDefinition() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, Exit(), DoEnter(), DoReinforceEndCheck(), Enter(), ToVulnerable(), ToReinforce() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, LookUpGrindAmount(), IsTargetSelectionValid(), GetTargetByStructureUnit(), ListMissionTypes(), GetRewardItems(), GetStandingChanges(), GetStartItems() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_fetch_item(), Visit_MissionTarget_harvest_plant(), Visit_MissionTarget_find_artifact(), Visit_MissionTarget_scan_container(), Visit_MissionTarget_scan_unit(), Visit_MissionTarget_scan_mineral(), Visit_MissionTarget_dock_in() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, foreach(), CreateWithRandomEID(), for(), GetMaxBuyOrderCount(), GetItemsCount(), GetMarketTaxRate(), GetMarketFeeRate() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, switch(), TakeOver(), SetOnlineStatus(), OnDeleteFromDb(), ModifyConstructionLevel(), IsVisible() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, Enter(), DecreaseCore(), CreateFromCurrentAmmo(), return(), ResetTimer(), Perpetuum.Modules (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.05
Nodes (37): Position.cs, IsWithinOrEqualRange(), IsTileChange(), IsValid(), GetEightNeighbours(), GetHashCode(), GetPositionTowards2D(), Vector3() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, CollectComponentsForCPRG(), CleanUpAllTargets(), CollectIncompleteTargetsByType(), ChooseNpcRace(), AddParticipantsToInfo(), AddStaticInfoDictionary(), WriteSuccessLogToSqlAllTargets() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, OnEnterZone(), OnLockError(), OnLockStateChanged(), AddChild(), AcceptVisitor(), OnBeforeRemovedFromZone(), OnDamageTaken() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, SignOut(), SessionEventHandler(), SessionConnection(), SignIn(), OnCharacterSelected(), ISession (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, GetInConnectionsMax(), GetConnections(), GetConnectionByObject(), DeleteConnectionFromDb(), ContainsConnection(), DebugInfo() (+25 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, Filter(), CountTypeOnZone(), CreateTargetInProgress(), DeleteByStrucureEid(), MissionTargetInProgressFactory(), ModifyWithRecord(), Perpetuum.Services.MissionEngine.MissionTargets (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, while(), Update(), var(), SendFinalStandingsMail(), SendActivationMailToOnlineCharacters(), SelectDailyPool() (+24 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreatePlayersMap(), CreatePlantsMap(), CreateNPCMap(), HandleRequest(), return(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, switch() (+24 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetTimeEfficiencyPercentage(), GetMaterialEfficiencyPercentage(), GetOrCreateCalibrationProgram(), GetMaterialPoints(), CreateCalibratedLine(), CheckOwner(), CountLinesForCharacter() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, GetActiveHostiles(), CalculateMaxCombatRange(), CalculateCombatRange(), CanAddThreatTo(), LookingForHarvestingTargets(), LookingForMiningTargets(), IsInAggroRange() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, season_tier_claims(), MarkObjectiveBonusAwarded(), Perpetuum.Services.Seasons, GetParticipantRankings(), GetLeaderboardRewards(), GetObjectives(), GetPackageItems() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): Mill.cs, DecalibrateLine(), catch(), CreateWithRandomEID(), CalculateFinalTimeMultiplier(), CalculateProductionPrice(), CalibrateLine(), QueryMaterialAndTime() (+23 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, ToDictionary(), OnDeleteFromDb(), Perpetuum.Units.DockingBases, IsInRangeOf3D(), IsDockingAllowed(), IsInDockingRange() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, SetDespawnTime(), RiftNpcGroupInfo, SetConfig(), RiftActivator, Kill(), IsExcluded() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): Outpost.cs, InsertProductionLog(), InsertIntrusionLog(), InsertDockingRightsLog(), InsertIntrusionEffectLog(), foreach(), DeploySAP(), CleanUpIntrusionProductionStack() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendArea(), AppendUShort(), AppendUInt64Array(), AppendPosition(), AppendStream(), Skip(), ReadUShort() (+22 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnEnterZone(), OnOnlineStatusChanged(), OnConnectionDeleted(), if(), GetDebugInfo(), GetFacilityType() (+21 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, GetStandingPoints(), GetStandingOfOwnerToCharacter(), GetSlotExtensionBonus(), GetShortenedProductionTime(), ToString(), SetConnected(), ReturnReservedItems() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, LockHandler(), IsInLockingRange(), IsLocked(), GetLockByPositionString(), GetLockByEid(), GetLockByPosition() (+20 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, CreateMarketOrderFromRecord(), cast(), Update(), NotImplementedException(), Perpetuum.Services.MarketEngine, MarketOrderRepository() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CleanUpExpiredAssignmentsAsync(), CleanUpExpiredAssignments(), CharacterDeleted(), CancelWaitingTransportAssignment(), TransportAssignmentHistory(), TryDeliverPossibleTransportAssignments(), WHERE() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, PrototypeMissionTarget(), PopNpcMissionTarget(), MissionTargetRunsOnZone(), Perpetuum.Services.MissionEngine.MissionTargets, ScanMineralMissionTarget(), ResearchMissionTarget() (+20 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, TakeOver(), SendNodeUpdate(), SetReinforceOffset(), SetOnlineStatus(), GetBandwidthUsage(), ForceDailyOffset() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, CanDeleteVote(), AddRecruitedMember(), SendInsuranceList(), Perpetuum.Groups.Corporations, RemoveMember(), PayOut(), Leave() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, EnqueueMissionTargetAsync(), dictionaryBuilder(), catch(), AdvanceBonusInGang(), GetTargetInProgress_and_missionInProgressByTargetType(), foreach() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, LogoutRequest(), if(), LogGenxyException(), HandleMoveForward(), Disconnect(), BeamsMonitor(), catch() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, ToDictionary(), return(), SendUpdateToAllPossibleMembers(), OnUpdateToDb(), OnInsertToDb(), OnUpdate(), HasAccess() (+19 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Zone.cs, OnUnitUpdated(), OnUnitDead(), OnGangMemberRemoved(), OnSessionStopped(), OnGangMemberJoined(), OnGangCreate(), OnGangDisbanded() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, DiscordPinnableMessage(), GetAllChannels(), GetBannedCharacters(), DeleteChannel(), CreateChannel(), Announcement(), Talk() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, RemoveStorage(), Prototyper, RealMaxSlotsPerCharacter(), GetAdditiveComponentForTime(), GetAdditiveComponentForMaterial(), foreach() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, ConvertStringArray(), ConvertString(), ConvertPositionArray(), ConvertPosition(), ConvertExpandoObject(), ConvertDecimalArray(), ConvertDictionary() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, ToDictionary(), select(), StartBulletin(), SendBulletinUpdate(), IBulletinHandler, GetEntryOwner() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, RemoveFromAllDocuments(), UnRegisterCharacterFromDocument(), RemoveViewer(), OnCorporationLeave(), OnDocumentTransfer(), Perpetuum.Groups.Corporations (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Character.cs, LogTransaction(), GetWallet(), if(), WriteValueToDb(), RemoveAccountIdFromCache(), SetExtension(), SetExtensions() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Container.cs, AddChild(), AcceptVisitor(), RemoveItemFromTree(), RemoveItemByDefinition(), RemoveChild(), RebuildTree(), IsLogSkipped() (+18 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetCorporationScores(), BuildSAPInfoPacket(), AppendPlayerTopScoresToPacket(), AddToZone(), IncrementScore(), IncrementPlayerScore(), IncrementNpcScore() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, SetTargetPosition_RandomTarget(), SetDefinitionAsPlantMineralFromPool(), SetPrimaryDefinitionFromItemPools(), SetSecondaryDefinitionFromMissionItemsPool(), SetDefinitionAsNpcFromPool(), ScaleQuantityWithMissionLevel(), SetDefinitionAsCPRGFromPool() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, HandleBossOutpostDeath(), GetHashCode(), HandleBossOutpostAggro(), GetNextSpawnTime(), OnSafeDespawn(), Perpetuum.Zones.NpcSystem (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, RemoveTierRow(), SeasonWizardViewModel(), TryParseHHmm(), AddTierRow(), ApplyTimeText(), Back(), BuildSeasonScript() (+17 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, GetCorporationPaidProductionsByFacililtyAndCharacter(), GetByCorporation(), GetCorporationPaidProductionsByCharacter(), Factory(), cast(), CreateProductionInProgressFromRecord(), ToString() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): Entity.cs, OnLoadFromDb(), RebuildTree(), Perpetuum.EntityFramework, OnUpdateToDb(), GetFullTree(), AddManyChild(), ClearChildren() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, RunningMissionsCount(), RemoveMissionInProgress(), ResetMissionInProgressCollector(), RunningMissionList(), FindMissionInProgressByMissionId(), Factory(), DecreaseBonus() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, Update(), SetPrimaryDwellTime(), SetLock(), SetPrimaryUpdateDelay(), ToRetreatIndustrialDroneAI(), SelectPrimaryTarget() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, Deactivate(), AddTier(), CanExport(), AddObjective(), Activate(), OnObjectivePropertyChanged(), OnIsExportingChanged() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnRemovedFromZone(), OnOnlineStatusChanged(), OnInsertToDb(), OnEnterZone(), OnDead(), OnConnectionCreated() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, SetSpeedLow(), Start(), ScanZone(), SetSpeedHigh(), ProcessPlants(), PlantHandler() (+16 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, GetAllChannels(), GetBannedCharacters(), GetChannelByName(), DeleteChannel(), Perpetuum.Services.Channels, LeaveAllChannels() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, Update(), SelectPrimaryTarget(), SetPrimaryDwellTime(), TryMakeFreeLockSlotFor(), ReturnToHomePosition(), IsValidAttackPosition(), return() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, using(), PerpetuumException(), UpdateProperty(), switch(), GenerateHeat(), DealDamageToPosition() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, CheckUniqueModule(), EquipModuleOrThrow(), ChangeModuleOrThrow(), GetModule(), IsUsedSlot(), Initialize(), GetSlotFlagMask() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, AnyTargetForEventInfo(), CurrentTargetsByType(), Factory(), GetArtifactTargets(), TryGetLinkedTargetOrderForContainer(), SubmitItemToKiosk(), TryGetLinkedTargetOrder() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, switch(), SendDrawFunctionFinished(), PlaceOneType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, SaveInfoAsync(), InitPoints() (+15 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, CheckElapsed(), Enter(), DoSpawning(), Exit(), OnExit(), NullRoamingState() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, GetMyOpenVotes(), DeleteVote(), CreateVoteDescriptionFromRecord(), EvaluateVote(), InsertVote(), GetVotesByGroup() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, InitProductionDescriptions(), GetFacility(), InitLoadFacilities(), if(), CheckProductions(), AddFacilityToCache(), AddToRunningProductions() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, InitAmmo(), GetBeamType(), GetLock(), GenerateHeat(), OnError(), LockChangedHandler(), LOSCheckAndCreateBeam() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetPriceCollectorByMarket(), GetAveragePriceByMarket(), GetGlobalAverageHistory(), GetAllVisibleMarketsFor(), select(), TryGetDockingBaseEidForMarketEid() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, for(), Equals(), DecreaseValue(), GetTotalAmount(), GetNearestMineralPosition(), GetOffset() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, CalculateNominalResearchTimeSeconds(), GetAdditiveComponentForTimeWithLevelDifference(), EndProduction(), GetAdditiveComponentForTime(), GetAdditiveComponent(), RealMaxSlotsPerCharacter(), MoveItemsToStorage() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, Create(), CorporateHangar, Contains(), CollectHangarRentAsync(), OnInsertToDb(), Perpetuum.Groups.Corporations, SetHangarAccess() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectNode(), OnWarmUpCycle(), OnUpdateToDb(), TryCollectCoreConsumption(), ToDictionary(), GetTargetUnits() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): Player.cs, ApplyEffect(), AddInCombatWith(), SendError(), switch(), SetCombatState(), SaveCombatLog(), UpdateVisibility() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, GetConditions(), GetCorporationInsurances(), GetInsuranceEndDates(), GetInsurance(), select(), LoadInsurancePrices(), Perpetuum.Services.Insurance (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TerrainUpdateMonitor(), TileUpdateInfo(), UnsubscribeLayerUpdatedEvents(), switch(), Perpetuum.Zones.Terrains, SubscribeLayerUpdatedEvents() (+14 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, BuildLayerUpdatePacket(), CountPlantsInArea(), ForEachAll(), DamageToPlant(), action(), while(), UpdateAreaFromPacket() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), var(), return(), CollectPackageItemDefsAsync(), AddSeasonMergeAsync(), AddPackagesMergeAsync() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EconomyMarketHealthRepository(), EconomyMoneySupplyRepository(), EconomySinkRepository(), EconomyRepository(), SeasonRepository(), OpenSettings(), Perpetuum.AdminTool.ViewModels (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, GetOrCreateMissionInProgressCollector(), foreach(), GetOrAddBonusCollector(), CheckBonusExpire(), MissionExpireCycle(), LoadMissionBonuses(), MissionAdministrator() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, switch(), PerpetuumException(), ResetMissionDataCache(), SetTriggeredMissions(), MissionDataCache(), InitMissionConstants(), InitPossibleMinerals() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): Item.cs, UnstackAll(), while(), UpdateRelatedProperties(), Item, GetPropertyModifier(), GetOrThrow(), Initialize() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, Perpetuum.Zones.PBS, IEnergyStateFactory, IEnergyState, Init(), ActiveCoreUserNodeState(), ActiveRawCoreState(), AddToDictionary() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_harvest_plant(), Visit_MissionTarget_RND_find_artifact(), PerpetuumException(), Visit_MissionTarget(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_use_switch(), Visit_MissionTarget_RND_submit_item() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, GetTransferEfficiency(), IsCoreFull(), GetTransmitRadius(), GetMiniDebugInfo(), GetBlockingRadiusOrDefault(), AddThreat(), AddEffectsDebugInfo() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, ConstructionLevelChange(), AddToDictionary(), using(), TakeOver(), RemoveFromZone(), OnSave(), lock() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickPrototypeAttribute_Click(), PickPrototypeCategory_Click(), PickAttributeChassis_Click(), NewRobotDialog(), InitializeComponent(), Perpetuum.AdminTool.Views (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, UnlockEpAndReset(), Perpetuum.Accounting, PackageGenerateAll(), LogTransaction(), InsertPenaltyPoint(), GetEpForActivityHistory() (+13 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, UpdateToDb(), ToDictionary(), ToPrivateDictionary(), ToString(), GiveToVolunteer(), Expired(), GetContainer() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): Channel.cs, IsOnline(), CreateNotificationMessage(), foreach(), Equals(), SetMember(), SetId(), SetAdmin() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, MissionAdvanceDockInTarget(), Perpetuum.Services.MissionEngine, MissionHelper, PlaceRandomPoint(), RenumberDisplayOrders(), using(), UpdateMissionStructure() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TakeOver(), ToDictionary(), TryCollectCoreConsumption(), SetOnlineStatus(), Perpetuum.Zones.PBS.Turrets, OnRemovedFromZone(), OnEnterZone() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, GetLocks(), GetLockByUnit(), GetLockByPosition(), GetLockPackets(), GetFinishedPrimaryLock(), AddLock() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, ToRetreatCombatDroneAI(), SelectPrimaryTarget(), ToGuardCombatDroneAI(), ToEscortCombatDroneAI(), ToAttackCombatDroneAI(), return(), ReturnToHomePosition() (+12 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): Mission.cs, GetMissionAverageSeconds(), GetHitMitigationBonus(), Filter(), foreach(), GenerateMyDictionary(), CheckRequiredStandingsToOtherAlliances(), CheckConsistency() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, AddProperty(), AcceptVisitor(), catch(), CalculateEp(), Perpetuum.Modules, if() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, catch(), GetGenericMappingAsync(), DeletePortMapAsync(), GetAllMappingsAsync(), GetExternalIPAsync(), while() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, using(), EquipChange(), CheckPlayerState(), CheckPvpState(), DoChange(), Perpetuum.RequestHandlers.Zone.Containers (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, AddDebugInfoToDictionary(), CloseAllChannels(), BandwidthHandler(), ProcessReleasedChannels(), Perpetuum.Zones.RemoteControl, OnRemoteChannelDeactivated() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, lock(), HasAccess(), if(), foreach(), CanRemoveIfEmpty() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, CorrectOnly(), CheckKillDistance(), Clone(), Commit(), return(), ProcessAll(), IsCloserThan() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, while(), return(), using(), WaitForLootGenerator(), GetCapsuleDefinitionByPBSObjectDefinition(), DropLootToZoneFromBaseItems(), foreach() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, OnEnterZone(), OnConnectionDeleted(), OnDead(), OnConnectionCreated(), ToDictionary(), PBSActiveObjectAction(), return() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveItemsByCategoryFlags(), Perpetuum.Services.MarketEngine, InsertGammaPlasmaOrders(), MarketHelper(), LoadDefaultMarketsToDictionary(), if() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, UnpackMany(), using(), StackMany(), Perpetuum.Items, SendErrorMessageToOwner(), Repair() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_GetUserVariableData(), UnixTimeStampToDateTime(), SteamManager(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_BUserOwnsAppInTicket(), SteamEncryptedAppTicket_BUserIsVacBanned() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToOnlineCharacters(), SendToCharacter(), SendToClient(), SendToCharacters(), SendToAccount(), Perpetuum (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToString(), SetMember(), IsMember(), Perpetuum.Groups.Gangs, RemoveMember(), HasRole() (+11 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, Send(), Perpetuum, FromRequest(), Factory(), BuildData(), Build(), WrapToResult() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, GetStateMessage(), foreach(), GetOutpostName(), for(), UpdateState(), switch() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, CreateNode(), for(), GetNearestNode(), GetNode(), Perpetuum.Zones.Terrains.Materials.Minerals, OnNodeExpired(), OnNodeDecrease() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, MissionBonus(), GetKey(), if(), Init(), Timeout(), SaveToDb() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, UnitDespawnHelper(), UnitDespawnStrategy(), Update(), ApplyDespawnEffect(), Cancel(), TryReApplyDespawnEffect() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Delete(), Add(), GetByDefinition(), Get(), GetAll() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, unchecked(), while(), ToInt(), ToFixedFloat(), LimitWithFalloff(), CosineInterpolate(), ToBool() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, VarName(), while(), AddEnablerExtensionsAsync(), AddEntityDefaultsMergeAsync(), AddPrototypesAsync(), AddItemResearchLevelsAsync() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapDefinition(), WithPoints(), WithOverrideRelations(), StabilityAffectingEvent, WithOutpost(), AddParticipants() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): Npc.cs, OnEnterZone(), HandleNpcDeadAsync(), IsHostileFor(), OnDead(), UpdateVisibility(), Tag(), ShouldFlee() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Perpetuum.Zones.NpcSystem.AI, FillModuleActivators(), if(), foreach(), GetPrimaryTerrainLock(), Update() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, IStrongholdPlayerStateManager, DoDespawnAction(), if(), IsSameZone(), SendEntryMessage(), OnPlayerEnterZone() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, PlantInfo, IsPlantOnMaximumState(), IsWallInLastFewStates(), Perpetuum.Zones.Terrains.Materials.Plants, SetPlant(), SetGroundType() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllLines(), ReadAllText(), ToString(), ReadAllBytes(), ReadAllLines(), MoveFile() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, SaveAsync(), SeedTranslations(), OnCloneLegChanged(), OnCloneChassisChanged(), OnCloneHeadChanged(), OnCloneInventoryChanged() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddToDictionary(), AddDirectPresenceToPosition(), GetAttachedDisplayOrderForContainer(), CanHandleMissionEvent(), AttachToNpc(), DropLootFromSecondaryDefinition(), Log() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, UpdatePresence(), Update(), SpawnRandom(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, OnPresenceExpired(), ResetSpawnTimer() (+10 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, DeleteAll(), Delete(), Add(), CreateLootItemFromRecord(), if() (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetAdditiveComponent(), GetMaterialExtensionBonus(), GetDockingBase(), GetFacilityInfo(), catch(), RealMaxSlotsPerCharacter() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, AStarFinder(), HasPath(), GetNeighbors(), foreach(), if(), Perpetuum.PathFinders (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): Container.cs, return(), Save(), using(), AddLogEntry(), AddItem(), RemoveItemOrThrow(), RelocateItem() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, FindResearchKitDefinitionByLevel(), CheckReprocessCondition(), DeleteComponentFromSql(), DeleteAllComponentsFromSql(), ProductionLogList(), ProcessComponentRequirement(), ProductionLogInsert() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, CalculateBufferOffset(), CalculateSlopeByAltitude(), for(), CheckOneTileForSlope(), TerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, CloseAllChannels(), AddProperty(), AcceptVisitor(), ConsumeAmmo(), GetSpawnPosition(), HasFreeBandwidthFor() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, ActiveCycleWork(), AcceptVisitor(), GetKickStartCoreRatio(), DelayedStartState(), GetCoreDemand(), Enter(), OnWarmUpCycle() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, LoadTree(), Load(), LoadByOwner(), LoadRawTree(), Update(), GetFirstLevelChildrenByOwner() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): Market.cs, BuyOrderFulfilledToCharacter(), AddCentralBank(), RecordWeeklyRawMatPurchase(), Market(), PayOutToSeller(), MarketTaxHelper(), if() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, UsedImplicitlyAttribute(), PublicAPIAttribute(), StringFormatMethodAttribute(), Perpetuum, PathReferenceAttribute(), BaseTypeRequiredAttribute() (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), SelectSupportTarget(), SnapshotFriendlyPositions(), ToHomeAI(), ToAggressorAI(), Enter(), HasLineOfSight() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, foreach(), CalculateFinalReward(), CollectStandingChanges(), CalculateReward(), VisitMission(), SelectRewards() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, RemoveRow(), TryAddNew(), TranslatedName(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, OpenNewRobotDialogAsync(), OpenNewItemDialogAsync() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleLottery(), HandleEPBoost(), HandleCalibrationTemplateItem(), Perpetuum.RequestHandlers, LogActivation(), LogRandomItemCreated() (+9 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, UpdateUnitVisibility(), OnUnitLockStateChanged(), Perpetuum.Zones.RemoteControl, OnUpdate(), SentryTurret(), UpdateVisibility() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, DynamicPresenceExtended(), DynamicPresence(), ClearFlocks(), OnFlockAllMembersDead(), foreach(), OnFlockAdded() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, using(), Save(), SetTurretType(), Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), IndustrialDrone() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, GetXmlElementText(), ContainsIgnoreCase(), Delay(), CancelAfter(), WhenAll(), ReadAsMany(), string() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout(), RemoveExpiredOrphansFromZone(), RemoveFromZone(), Update(), DoUpdate(), foreach() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, DamageWall(), CleanPlantOnTile(), Check(), if(), ForEachInCube(), GrowPlants(), for() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, CountSelectableByType(), Perpetuum.Services.MissionEngine, GetTerminalSpotsFromZone(), Init(), LoadByZoneId(), SetSelectableSpotAmount(), switch() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, for(), DoGetRelicListDictionary(), FindRelicPosition(), MakeRelic(), GetNextRelicType(), foreach() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, catch(), AcceptVisitor(), AddProperty(), CalculateEp(), using(), switch(), OnAction() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, GetTargetUnits(), EmitState(), Enter(), Exit(), PBSEffectSupplier, OnConnectionDeleted() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, ReadAllLines(), MoveFile(), ReadAllBytes(), Perpetuum.IO, CreateDirectory(), AppendAllText() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, ExpireWave(), foreach(), GetActiveReinforcments(), FindSpawnPosition(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, ToDictionary(), ToString(), GetValidModifyInfo(), GetBaseEid(), Factory(), GetMarket() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, Perpetuum, NextTimeSpan(), NextLong(), NextString(), NextInt(), NextDouble() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, SetItemName(), SetAllowDelete(), PerpetuumException(), SetRandomName(), Perpetuum.Containers, IsDeleteAllowed(), GetAssignmentInfo() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, LootItem(), if(), AsRepackaged(), Build(), Create() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, if(), foreach(), for(), GenerateNewFlagsMap(), CreatePlantMap(), CreateAndSave(), CreateMissionMapByLevels() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, DoExtractMinerals(), CheckEnablerEffect(), catch(), CreateBeam(), while(), OnGathererMaterial() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, SetBody(), ReadBody(), Perpetuum.Groups.Corporations, Rent(), CreateNewToSql(), UpdateOwnerToSql(), UpdateValidUntil() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionStructureTarget(), Init(), GenerateFakeInfoUseMissionLocation(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_massproduce() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, Perpetuum.Services.Looting, LoadNpcLootInfosFromDb(), LootGeneratorItemInfo(), LootService, LoadFlockLootInfosFromDb(), if() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, ServerAddsParticipant(), Update(), Start(), AbortMissionByRequest(), MissionStartFromFieldTerminal(), FindMissionInProgress() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), switch(), ToString(), ToDictionary(), RemoveAllMembersFromZone(), Perpetuum.Zones.NpcSystem.Flocks, OnMemberDead() (+8 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, SapAttackerSpawner(), if(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetHomePos(), ExpireWave() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, LoadDefinitionConfigs(), Perpetuum.EntityFramework, TryGet(), foreach(), CountNonEnabledDefinitions(), EntityDefaultReader() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, Strip(), switch(), UpdateState(), Perpetuum.Services.EventServices.EventProcessors, IsUpdatable(), HandleMessage(), GetNpcDef() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, foreach(), catch(), EconomyInsuranceViewModel(), CanRecalculate(), Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, Perpetuum.AdminTool.Seasons, LoadTiersAsync(), LoadTodaysDailyObjectivesAsync(), LoadTop10LeaderboardAsync(), LoadObjectiveCompletionAsync(), LoadObjectivesAsync(), LoadParticipantCountAsync() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, switch(), UpdateProperty(), Perpetuum.Modules, BlobEmissionProperty(), AddProperty(), AcceptVisitor() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Packet(), CombatLogPacket(), CreatePacketHeader(), if(), Send(), Reset() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, SendWeatherUpdate(), if(), OnSubscribe(), Perpetuum.Services.Weather, GetRandomWeather(), for() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, while(), Stop(), Update(), Start(), if(), GetFacilityAndCheckDocking() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, OnFlockAdded(), OnFlockAllMembersDead(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences, RemoveFlock(), Update() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, InsertChunk(), if(), foreach(), Init(), Perpetuum.Services.MissionEngine, MissionResolveTester() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, ProcessExpiredEffects(), GetEffectsByCategory(), GetEffectsByType(), Perpetuum.Zones.Effects, EffectPropertyUpdateHelper, Apply(), CanApplyEffect() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnSaveClick(), OnStructuredEditClick(), OnValidateClick(), while() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfNullOrEmpty(), ThrowIfZero(), ThrowIfTrue(), exceptionFactory(), ArgumentOutOfRangeException() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, if(), GetTargetsByPosition(), foreach(), GetTargetUnits(), FieldStealthEffectGenerator(), ApplyEffect() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, OnFilterTextChanged(), catch(), FlocksViewModel(), MatchesFilter(), TryAddNew(), SaveAll(), ResolvePresenceName() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, ToDebugDictionary(), RemoveFromZone(), UpdatePlayerVisibility(), BuildAndAddToZone(), GetLifeSpan(), GetPosition(), GetRelicInfo() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, MatchesFilter(), ExportTemplateAsync(), Discard(), CanExport(), ReloadAsync(), OnSelectedRowChanged(), OnIsLoadingChanged() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, SetType(), Factory(), SetOwnerToSource(), Perpetuum.Zones.Effects, SetSource(), WithTargetSelector(), WithToken() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, Clamp(), AllowExtras(), AllowAscii(), RemoveComment(), return(), RemoveSpecialCharacters() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdate(), BuildInsertObjective(), BuildInsertTier(), BuildInsertLeaderboardReward(), BuildUpdateTier(), Perpetuum.AdminTool.Seasons, BuildUpsertActivityRate() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, ForceSpawnRelicAt(), FindRelicPosition(), GetNextRelicType(), GetRelicCount(), Stop(), Update(), Perpetuum.Services.Relics (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, SendSparksList(), UnlockedSpark(), switch(), ResetSparks(), ActivateSpark(), ConvertCharacterWizardSparkIdToSpark(), DeactivateSpark() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, foreach(), CalculateSlopeByAltitude(), for(), CheckOneTileBySlope(), Perpetuum.RequestHandlers.Zone, HandleRequest(), lock() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): Gate.cs, IsVisible(), GetDebugInfo(), IsHostileFor(), GetUnitsWithinRange2D(), PerpetuumException(), OnEnterZone(), Perpetuum.Zones.Gates (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteArray(), Perpetuum.GenXY, writeAction(), ToString(), WriteString(), WriteULong(), WriteToken() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, foreach(), CreateSparkTeleport(), DeleteAndInform(), DeleteAllSparkTeleports(), GetSparkTeleportDescriptionInfos(), SparkTeleportHelper() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetCooldownInterval(), ToDictionary(), SetDespawnTime(), if(), MobileTeleport(), OnEnterZone() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, SetMany(), while(), ToString(), Set(), LayerTypeFlags(), return() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), foreach(), EntityRepository(), LoadDefaultsAsync(), Load(), LoadAsync() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, ZoneUnitServiceFactory(), UpdateDefaultUnit(), ZoneUnitService, RemoveUserUnit(), RemoveDefaultUnit(), if() (+7 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnLanguagesChanged(), OnAddLanguageClick(), OnReloadClick(), OnRemoveSelectedClick(), OnDataContextChanged(), Perpetuum.AdminTool.Views, while() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, GetAllChannelNamesByCharacter(), ChannelMemberRepository, Delete(), Get(), GetAllByCharacter(), Update() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, CreateGang(), ChangeLeader(), Perpetuum.Groups.Gangs, SetRole(), RemoveMember(), PerpetuumException() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, while(), switch(), GenerateNoise(), CreateMineralNode(), FindStartPosition(), Generate(), NormalizeNoise() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, ConsumeAmmo(), CreateBeam(), BlurTerraformingOperation(), SimpleTileTerraformingOperation(), LevelTerraformingOperation(), PerpetuumException() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, CreatePortalState(), foreach(), for(), DynamicPoolPresence(), CreateWaveState(), CreateDelayState() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, DeleteAll(), DeleteById(), Factory(), Get(), GetAll(), Perpetuum.Zones.Scanning.Results (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ReloadAsync(), OnRowPropertyChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), TryAddNew(), RobotTemplateRelationsViewModel() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Insert(), if(), GravelRepository(), GravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetDescription(), if(), SetActive(), Perpetuum.Zones.Teleporting, SelectTypeByZones(), SetTargetRange(), SetListable() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, if(), GetFlocksForPresenceLevel(), GetMaxLevelForPresence(), IEscalatingFlocksReader, IEscalatingPresenceFlockSelector, foreach() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, SaveAll(), SuggestNextDefinition(), ResolveName(), TryAddNew(), NpcLootViewModel(), MatchesFilter(), catch() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, StandingInfo(), ToDictionary(), TryGetStanding(), WriteStandingLog(), ReloadStandingForCharacter(), GetStandingLogs(), GetStandingsList() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, SendInfoToCharacter(), UseItem(), ToDictionary(), Perpetuum.Units.FieldTerminals, GetPublicContainer(), FieldTerminal() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, RedeemableItem(), ListGoodiePacks(), LoadRedeemableItemById(), Perpetuum.Services.Relay, GetNonRedeemedCampaignIds(), GetMyRedeemableItems(), Activate() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, Perpetuum.Zones.Decors, DrawDecorEnvironment(), DeleteDecorSql(), InsertDecorSql(), IDecorHandler, UpdateDecorSql() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, USING(), SeasonRepository, if(), while(), VALUES(), WITH(), TierDistributionRow() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, OnProcessNode(), GetHashCode(), FindPathAsync(), OnPathFinderDebug(), FindPath(), return() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, if(), foreach(), CanApplyEffect(), GetEffects(), AddEffect(), RemoveEffect() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonStatus(), SeasonRedeliverLeaderboard(), var(), SeasonInfo(), SeasonForceEnd(), SeasonAddRate(), SeasonDeactivate() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), OnApplyEffect(), Init(), OnEffectChanged(), if(), Enter(), ActiveWork() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, GetID(), GetByNameFromDB(), CreateRelicInfoFromRecord(), GetByIDFromDB(), GetEP(), GetFaction() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), ToHomeAI(), ToAggressorAI(), FindNewCoverPositionAsync(), FindCoverPosition(), Enter(), Exit() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.14
Nodes (14): Area.cs, ToString(), IntersectsWith(), Perpetuum, Position(), Point(), GetRandomPosition(), FromRectangle() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, if(), GetByEid(), GetByName(), GetOrThrow(), Get(), ToString() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsMember(), GetOrThrow(), if(), IsCorporationMember(), GetCharacterMembers(), DefaultAlliance (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.14
Nodes (14): Egg.cs, Validate(), EndProgressBar(), ClearSummoners(), Egg(), CheckSummoners(), AcceptVisitor(), StartProgressBar() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, RelicSpawnInfoReader(), Perpetuum.Services.Relics, Position(), RelicSpawnInfo(), if(), GetRelicInfo() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, InsertStandingLog(), GetStandingForCharacter(), InsertOrUpdate(), GetStandingLogs(), GetAll(), StandingRepository (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, InitStateMachine(), GrowingPresence(), IGrowingPresence, if(), foreach(), ClearFlocks() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, GetDockingBase(), AddNewCharacter(), GetBySchool(), DefaultCorporation(), AddMember(), GetFreelancerCorporation() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RenameSet(), LoadSetDetailAsync(), DeleteSet(), CreateSet(), EquipmentSetsViewModel(), AddMember(), AddThreshold() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, SerializeSlots(), Perpetuum.AdminTool.ViewModels, ReadModules(), RobotTemplateEditorViewModel(), OnLegDefinitionChanged(), OnChassisDefinitionChanged(), CategoryFlagsMask() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, Perpetuum.Units.DockingBases, GetMarket(), foreach(), GetDefaultDockingBases(), GetItemShop(), GetDockingBase(), LoadUnit() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, GetCleanDamages(), CalculateCleanDamages(), AddProperty(), UpdateAllProperties(), Initialize(), Perpetuum.Modules.Weapons (+6 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, switch(), Perpetuum.Robots, OverheatHandler(), ProcessOverheat(), RemoveAllOverheatEffects(), ItemPropertyModifier() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadVelocityAsync(), if(), LoadBasketAsync(), LoadAgeBucketsAsync(), LoadPriceIndexAsync(), LoadMarketDataAsync() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, EnqueueNewUpdates(), DequeueNewUpdates(), UpdateHolderCell(), Update(), GetVisibleArea(), TerrainUpdateNotifier() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, while(), RunAction(), Update(), Stop(), Start(), Perpetuum.Zones.Terrains.Materials.Minerals (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, NewItemDialogViewModel(), foreach(), nameof(), LoadCloneAsync(), InitializeAsync(), OnCloneSourceChanged(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, foreach(), AcceptVisitor(), AddProperty(), ItemPropertyModifier(), OnApplyingEffect(), OnStateChanged() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, Get(), Contains(), foreach(), Remove(), OnSessionDisconnected(), OnSessionRsaKeyReceived(), OnConnectionAccepted() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ToString(), UpdateUsedComponents(), GetRequiredComponentsInfo(), Factory(), GetPrototypeDefinition(), CreateRefineResult(), ScaleComponents() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, IsCategoryExists(), IsAny(), GetCategoryFlagsTree(), GetCategoryFlagsMask(), IsCategory(), return() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, Perpetuum.Groups.Alliances, IsAnyRole(), return(), switch(), foreach(), GetAllRoles() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, LoadNicFlowAsync(), LoadConfigAsync(), LoadCoveredMaterialsAsync(), LoadDerivedMaterialsAsync(), LoadGatherBreakdownAsync(), switch(), LoadPricingTraceAsync() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click(), PickCalibrationCategory_Click(), PickCategoryMain_Click(), Perpetuum.AdminTool.Views, PickAttributeMain_Click() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, CheckTargetForForgeAndThrowIfFailed(), CalibrationProgram(), AcceptVisitor(), ToString(), ToDictionary(), SetTargetFromConfig() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, CanRefresh(), AddBasketItem(), QueueSaveBasketItem(), OnIsLoadingChanged(), foreach(), EconomyMarketHealthViewModel() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SpreadDecorChanges(), Perpetuum.Zones.Decors, Initialize(), foreach(), InsertDecorSql(), SampleDecorEnvironment(), SpreadDecorDelete() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, RenewMappings(), Open.Nat, ReleaseAll(), ReleaseSessionMappings(), NatDiscoverer, DiscoverDevicesAsync() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, CheckZoneId(), catch(), CheckRequiredArgLength(), ChatCommand(), ZoneSetTilesControl(), SwitchZoneDegrade(), SendMessageToAll() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Create(), Subscribe(), Unsubscribe(), OnSubscribe(), Observable, OnError() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, OnPresenceExpired(), NpcSpawnEventHandler(), foreach(), GetHomePos(), HandleMessage(), GetNextWave() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, FixZ(), CreateArea(), IsWalkableForNpc(), GetPosition(), IsWalkable(), GetZ() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Distance(), Clamp(), Area(), Contains(), Slice(), FromRadius() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, return(), RemovePseudoThreat(), UpdatePseudoThreats(), SmartCreature(), AddThreat(), AddBodyPullThreat(), foreach() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateSingleBeamToPositions(), CreateAlignedDebugBeam(), CreateDebugBeam(), CreateBeams(), CreateBeam(), SendBeamsToPlayer() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): Position.cs, while(), Point(), Position(), if(), IsWithinRangeOf2D(), IsInRangeOf2D(), for() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, catch(), AnalyseReceivedResponse(), while(), Search(), Receive(), RaiseDeviceFound() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, while(), CheckPvpState(), GetFieldTerminal(), HandleRequest(), CheckFieldTerminalRange(), if() (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, GetMissionsInProgress(), AnyMissionFromTheListRunning(), AnyMissionOfCategotryAndLevelRunning(), AnyMissionOfCategotryRunning(), AddMissionInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, OnFilterTextChanged(), LoadAsync(), LoadSelectedDetailAsync(), NewPackage(), DeletePackage(), AddItem(), Perpetuum.AdminTool.ViewModels (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, StopShutDown(), Shutdown(), SendToAll(), StartShutdown(), StateToDictionary(), SendStateToAll() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, IncrementPlayerScore(), GenerateSpecimenProcessingItemList(), AppendTopScoresToPacket(), GetItemInfo(), AppendPlayerTopScoresToPacket(), UpdateProgess(), PlayerItemProgress (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Start(), foreach(), Perpetuum.Services.MissionEngine, if(), Factory(), Update() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, CheckLinearPath(), IsTerrainConditionsMatchInRange(), FindPassablePointInRadius(), FindWalkableArea(), ILayerFileIO, DoAoeDamageAsync(), ToWorldPosition() (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, WaitForStop(), TerrainFactory(), using(), switch(), TryInitUpnp(), PerpetuumBootstrapper, Start() (+5 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, ToDebugDictionary(), SetAlive(), IsAlive(), PopRelic(), Perpetuum.Services.Relics, RemoveFromZone() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, Delete(), CompressNodeValues(), DecompressNodeValues(), using(), Perpetuum.Zones.Terrains.Materials.Minerals, GetAll() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, TrainingExitStrategy(), if(), switch(), Perpetuum.Zones.Teleporting.Strategies, HardcodedLookUp(), foreach() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadAllianceRaces(), Perpetuum.Groups.Corporations, LoadCorporationInfo(), GetAllianceName(), GetAllianceEidByCorporationEid(), GetPureCorpsByAlliance(), GetByAlliance() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, switch(), UpdateProperty(), Perpetuum.Zones.Scanning.Modules, MiningProbeAccuracy(), ConsumeAmmo(), if() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteToOutbox(), WriteMailToTargets(), Perpetuum.Services.Mail, if(), OpenMail(), NewMassMailCount() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, ResolveSpawnName(), SaveAll(), RemoveSelected(), ReloadAsync(), TryAddNew(), OnSelectedRowChanged(), MatchesFilter() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, StartSending(), OnProcessOutputRawData(), Perpetuum.Network, Send(), ReceiveCallback(), OnDisconnected(), CreatePacket() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, LoadRawTree(), Perpetuum.EntityFramework, Update(), LoadTree(), LoadByOwner(), Insert(), GetChildrenCount() (+5 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, catch(), foreach(), InitRelayManager(), ReleaseAllUpnp(), InitGame(), InitContainer(), Map() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, ServerInfoManager(), Deserialize(), IServerInfoManager, PostCurrentServerInfoToWebService(), Perpetuum.Services.Relay (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, Perpetuum.AdminTool.Views, OnRemoveClick(), OnShowFlocksClick(), OnSaveClick(), OnReloadClick(), OnAddClick() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo(), using(), HandleRequest(), if(), CheckActiveModules() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, SendToClient(), SendToOnlineCharacters(), ICorporationMessageSender, SendByCorporationRole(), SendToCharacter(), SendToAll() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, ToString(), SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, if(), GetNextPresence(), NotImplementedException() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, OnEnterZone(), Initialize(), OnRemovedFromZone(), OnSummonSuccess(), OnDead(), GetConstructionRadius(), CheckDefinitionRelatedConditionsOrThrow() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Perpetuum.Services.Economy, Stop(), Init(), Start(), TakeSnapshot(), Update() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Perpetuum.Zones.Beams, IBeamBuilder, Build(), Beam(), WithType(), WithTarget(), WithSource() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, GetQueueInfoDictionary(), Perpetuum.Zones, foreach(), ProcessQueue(), ProcessQueueAsync(), Update(), RemovePlayer() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawMissionTargetLog(), ArgumentOutOfRangeException(), DrawEllipseOnPoint(), switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, FromRecord(), SendBitmapFinished() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, RefineQuery(), Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), Refine(), GetMaterialExtensionBonus(), GetMaterialMultiplier() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, Connect(), ClientConnection(), SendHandshake(), Send(), SendAsync(), OnReceived() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage(), ToDictionary(), Perpetuum.Containers, GetCorporationHangarRentInfo(), if(), GetParentDockingBase() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetStaticUnits(), GetBuildingsDictionaryForCharacter(), Perpetuum.Zones, UpdateUnitRelations(), IsOverlappingWithCategory(), GetUnitOrThrow(), GetUnitsWithinRange2D() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, Clear(), Update(), while(), Pop(), Perpetuum.StateMachines, Push() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, InfoBuilder(), GetEntityDefaults(), if(), HandleRequest(), catch(), Visit() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, foreach(), CollectMyMissions(), ToString(), ToDictionary(), Init(), Perpetuum.Services.MissionEngine.Missions (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, GetRandomIndustrialNpc(), GetStarterMaster(), GetRelatedTemplateOrDefault(), GetRelatedTemplate(), GetRandomDummyDecoyOthers(), Perpetuum.Items.Templates (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, foreach(), Delete(), PauseProduction(), if(), GetAllByFacility(), ProductionInProgress(), ProductionInProgressRepository() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, CheckActiveModules(), using(), UnequipAmmo, if(), CheckPvpState(), HandleRequest() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), UnstackAmount, HandleRequest(), if(), Perpetuum.RequestHandlers (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, return(), IsInRange(), Perpetuum, OffsetInDirection(), GetNonDiagonalNeighbours(), while(), ToVector2() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, IsDetected(), AcceptVisitor(), HasCommandBotPrimaryLock(), UpdateVisibility(), Perpetuum.Zones.RemoteControl, OnAggression(), OnUpdate() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, SetNetworkVisibleOnTerritoryMap(), SetDockingBaseVisibleOnMap(), PBSTerritorialVisibilityHelper(), NetworkMapVisibility(), Init(), OnSave() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.17
Nodes (12): Damage.cs, CalculatePlantDamages(), Build(), CalculateDamages(), WithDamages(), foreach(), DamageBuilder, IDamageBuilder (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree(), GetExtensionIDsByName(), GetExtensionsByAggregateField(), GetExtensionName(), GetExtensionByName() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, CancelLogout(), SendBeamIfVisible(), ResetLogoutTimer(), IZoneSession, SendBeam(), Perpetuum.Zones (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SendDeviceDead(), SetDespawnTime(), ReloadRegistration(), OnDeviceDead(), if(), OnUnitsFound(), IsAllProbesVisible() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, ReleaseSessionMappings(), GetSpecificMappingAsync(), Open.Nat, RegisterMapping(), ReleaseAll(), if(), GetAllMappingsAsync() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, CreateGang(), ChangeLeader(), Perpetuum.Groups.Gangs, IGangManager, DisbandGang(), JoinMember() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, ToDebugString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, if(), IndustrialValueManager, foreach(), GetMostValuableTarget() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, CreateValidator(), TargetSelectionValidator(), IsTargetSelectionValid(), LoadAllValidators(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ITargetSelectionValidator (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, catch(), AcceptVisitor(), CanUseAndCheckError(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), CreateSuccessBeam(), OnUpdate() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, TrySpawnRift(), ToString(), ICustomRiftConfigReader, Perpetuum.Services.RiftSystem, IN(), IsExcluded(), GetExclusionCategories() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, GetCellCoordIndex(), Grid(), GetCells(), GetCell(), foreach(), Perpetuum.Collections.Spatial (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository(), LoadAllBalancesAsync(), while(), LoadTotalNicAsync(), LoadSnapshotsAsync(), LoadIdleNicAsync() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, GetUnitsWithinRange2D(), foreach(), UpdateVisibilityOf(), UpdatePlayerVisibility(), IsDetected(), Perpetuum.Units, IsVisible() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), SpawnNextWave(), RunTask(), IsValidSpawnPosition(), IsLocalRadiusClearForBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, NextWaveReady() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, RecordToDictionary(), IsDBNull(), GetValue(), RecordsToDictionary(), Perpetuum.Data, valueFactory(), GetStepper() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, return(), ToString(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralConfiguration, IMineralConfigurationReader, IMineralConfiguration (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), ToDictionary(), InsertToDb(), return(), Perpetuum.Zones.PBS.Connections, GetDisplayType(), Equals() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, Stop(), SendPacket(), ResetLogoutTimer(), SendBeamIfVisible(), SendBeam(), Perpetuum.Zones (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, WallHealer, OnUpdate(), Initialize(), OnEnterZone(), Kill(), IsMedicineLeft(), GetWallHealerRadius() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), Get(), Exists(), GetDefinitionsByCategoryFlag(), GetByCategoryFlags(), GetByEid() (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), ToString(), IsRoamingPosition(), FindSpawnPosition(), for(), FindNextRoamingPosition(), GetHashCode() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, SetIdExpr(), Perpetuum.AdminTool.EquipmentSets, BuildRenameSet(), BuildInsertMember(), BuildUpsertThreshold(), BuildInsertSet() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), ToString(), AppendToPacket(), AddToDictionary(), ToPropertyModifier(), IsRelated(), ItemProperty() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), switch(), Update(), using(), Point() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToString(), MissionStandingRequirement(), MissionProgressUpdate, MissionStandingChange(), MissionIssuer(), CheckStanding() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, AcceptVisitor(), RemoveEffect(), if(), CanApplyEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, ModifyFalloff(), GetParentRobot(), ModifyCycleTime(), if(), GetParentModule(), GetOrLoadParentEntity() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), ToDictionary(), OnUpdate(), IsContributing(), GetLevelIncrease(), OnEnterZone(), GetDebugInfo() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, SetLogging(), ReloadItems(), OnLoadFromDb(), if(), Perpetuum.Groups.Corporations, CreateCorporateHangarFolder() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, ToString(), OnArmorChanged(), SetFlag(), return(), if(), Perpetuum.Units (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, SendWelcomeMailExitTutorial(), using(), Perpetuum.Services.Mail, MoveToFolder(), ListUsedFolders(), OpenMail(), NewMailCount() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): Presence.cs, Update(), ToString(), OnFlockNpcCreated(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences, FlockFactory(), LoadFlocks() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, values(), GetLandMineEids(), GetOrThrow(), Perpetuum.Groups.Corporations, GetMaximumProbeAmount(), GetProximityProbeEids() (+4 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, SelectById(), GetEnumerator(), GetAll(), GetLevel(), if(), Perpetuum.Services.ExtensionService (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnSaveClick(), OnTestClick(), PwdBox_PasswordChanged(), Perpetuum.AdminTool.Views, OnCancelClick(), catch() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, HasMembers(), Get(), GetAllByCharacter(), Delete(), IChannelMemberRepository, Insert() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, InsertAndGetIdentity(), CalculateHashCode(), if(), Insert(), foreach(), ToDictionary() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, _updater(), Update(), foreach(), Stop(), Perpetuum.Threading.Process, Start() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ContainerLocator, ToDictionary(), switch(), ToString(), Insert(), FromRecord(), GetIssuerCorporationByCategory() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), SplittableLootGenerator(), Perpetuum.Services.Looting, LootGenerator(), GetGenerators(), foreach() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, catch(), while(), StartServer(), Perpetuum.ServerService2, PerpetuumServerService2(), ServerStart() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, ZoneRiftConfigRepository(), ZoneRiftConfigReader(), Perpetuum.Services.RiftSystem, GetMaxRifts(), GetZoneConfig(), GetForZone() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, CompositeProcess(), if(), AsyncProcess(), TimedProcess(), Perpetuum.Threading.Process, AsTimed() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, HasRole(), GetHighestContainerAccess(), ClearRole(), GetRelatedRemoveAccess(), HasAllRoles(), CleanUpCharacterPBSRoles(), SetRole() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, OnAction(), SetupEffect(), Perpetuum.Modules, OnError(), ConsumePlasma(), AddProperty() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Perpetuum.Threading.Process, foreach(), IProcessManager, if(), AddProcess(), RemoveProcess() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Packages, foreach(), BuildInsertPackageWithItems(), BuildInsertPackage(), BuildDeletePackageItem() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, Perpetuum.Services.Standing, GetReputationFor(), GetStandingLogs(), IStandingHandler, GetStandingsList(), SetStanding() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, OnEffectChanged(), Remove(), Update(), if(), RemoveEffects(), while(), EffectHandler() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, ToDictionary(), Perpetuum.EntityFramework, if(), return(), TierInfo(), GetHashCode() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, Delete(), GetBySteamId(), GetAccessLevel(), AccountRepository, GetAll(), PerpetuumException(), Update() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, CreateSystemStorage(), GetPricePerSecond(), foreach(), CheckFacilitySlots(), GetDockingBase(), OnRemoveFromGame(), InitConnected() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Equals(), Perpetuum, FromDbDataRecord(), GetHashCode(), Extension(), if() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, LoadInsuranceCoverageAsync(), EconomySinkRepository(), LoadActivePlayerCountAsync(), if(), LoadAsync(), Perpetuum.AdminTool.Economy (+3 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, BeamService(), Add(), Remove(), OnSubscribe(), foreach(), Perpetuum.Zones.Beams (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Save(), Log(), Perpetuum.Zones.CombatLogs, if(), Factory(), Expired() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), BeginSummonState(), Enter(), AddSummoner(), WaitForSummonersState(), if(), Summoner() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, BuildStatChanges(), BuildInsertEntityWithStats(), AddIfChanged(), RawSqlChange(), ComputeDeleteChanges(), foreach() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), FillModuleActivators(), ToHomeAI(), ShouldStopFleeing(), ComputeRetreatDistance() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Start(), Perpetuum.Services.Insurance, InsurancePriceRefreshService, if(), RefreshAsync(), Refresh() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, Perpetuum.Zones.PBS.ArmorRepairers, OnUpdate(), CreateWarmUpEnergyState(), GetDebugInfo(), OnEnterZone(), GetChargeAmount(), TryCollectCoreConsumption() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, RobotTemplateFactory(), ModulesFromDictionary(), OnBuild(), OnValidate(), Perpetuum.Items.Templates, ItemsFromDictionary(), BuildComponents() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, if(), ApplyBlobPenalty(), BlobEffectProperty(), BlobHandler(), CalculateValue(), UpdateBlob() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, switch(), PlantHarvester(), return(), if(), PerpetuumException(), GetHarvestedAmountPerCycle() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): SAP.cs, AppendTopScoresToPacket(), SAPPlayerInfo(), OnRemove(), OnTakeOver(), if(), foreach(), ExtendTimerOnce() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, IsHostilePlayer(), AddThreat(), SetCommandRobot(), Scoop(), RemoteChannelDeactivated(), OnUpdate(), RemoveFromZone() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, UpnpNatDeviceInfo(), switch(), BuildUpnpNatDeviceInfo(), Open.Nat.Upnp, IsValidControllerService(), IsValidClient(), lock() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, CollectBlockingHeight(), CollectEnvironmentData(), FromDictionary(), ToDictionary(), Position(), Perpetuum.Zones.Environments, Tile (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, if(), ContainerScannerModule, foreach(), BuildScanResultPacket(), ContainerScanner(), Perpetuum.Zones.Scanning.Modules (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, using(), GetMySitesLog(), IntrusionHelper, Perpetuum.Zones.Intrusion, AddOwnerIncome(), DoSiegeCorporationSharePayOut() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, using(), Perpetuum.Zones.PlantTools, return(), PerpetuumException(), GetTargetPlantType(), CountNonDiagonalPlants(), catch() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, if(), OptionalPropertyCollection, OptionalPropertyChangeEventHandler(), OnPropertyChanged(), GetEnumerator() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), Perpetuum.Zones.Teleporting, ToDictionary(), OnRemovedFromZone(), GetSourceList(), OnEnterZone() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, TryGetMaxHomeRange(), TryGetMinSlope(), ToString(), while(), FindNextRoamingPosition(), GetHashCode(), FindSpawnPosition() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, Perpetuum.Items, ToString(), ToDictionary(), ResetToDefaultValue(), Multiply(), Add(), ArgumentOutOfRangeException() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), if(), switch(), foreach(), ConvertLong(), converter(), ConvertIntArray() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawWorstSpotsMap(), foreach(), if(), GetColorBySpotType(), DrawEllipseOnPoint() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, HandleOffensivePVPCheck(), ActiveModule(), AddProperty(), CreateBeam(), GetLineOfSight(), ModifyValueByOptimalRange(), SendModuleStateToPlayer() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), Perpetuum.Services.Standing, GetStandingLogs(), IStandingRepository, InsertStandingLog() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, Perpetuum.AdminTool.NewItem, LoadFromClone(), UpdateCategory(), RemoveComponent(), if(), foreach() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, SubmitMore(), HighwaySegmentInfo, Start(), Perpetuum.Zones.PBS, IsPointWithinRange(), Factory(), BoundingArea() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, WriteLog(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToAggressorAI(), ReturnToHomePosition() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): Module.cs, Unequip(), ParentIsPlayer(), Perpetuum.Modules, ToDictionary(), SimulateRobotPropertyModifiers(), BuildModuleInfoPacket(), UpdateProperty() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), LogEventBase(), CorporationTechTreeLogger(), CharacterTechTreeLogger(), GetLogEventRecords() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, while(), OnPickCategoryClick(), OnDiscardClick(), OnSaveClick(), Perpetuum.AdminTool.Views, OnAddStatClick(), EntityDetailView() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, MemberJoin(), if(), ChannelLoggerFactory(), Log(), IChannelLogger, TopicChanged() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, CancelAllCorporationOrders(), AddMember(), return(), PerpetuumException(), if(), GetMemberRole(), LogTransaction() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, PmpSearcher(), IsSearchAddress(), if(), PmpNatDevice(), Open.Nat.Pmp, Discover() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): Presence.cs, Log(), CreateAndAddFlocks(), foreach(), if(), CreateAndAddFlock(), OnUpdate(), Presence() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnRemoveClick(), OnSaveClick(), OnAddClick(), if() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Contains(), foreach(), GetOrAddHostile(), if() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigReader(), RelicZoneConfig(), RelicZoneConfigRepository(), Perpetuum.Services.Relics, GetZoneConfig(), CreateRelicZoneConfigFromRecord() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, HandleMissionEvent(), DropLootFromSecondaryDefinitionToZone(), AttachToUnit(), foreach(), ZoneMissionTarget(), ProgressCounter(), ToDictionary() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, primaryLockSelectionStrategy(), GetStrategy(), CombatTargetSelectionStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TryInvokeStrategy(), TargetPropagatedPrimary(), TargetRandom() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, MakeRelic(), if(), OutpostRelicManager(), Perpetuum.Services.Relics, RefreshBeam(), for() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, GetGangIDByMember(), Get(), DeleteMember(), GetAll(), Delete(), UpdateLeader(), Update() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ToString(), ToArea(), while(), Perpetuum.Collections.Spatial, GetNeighbours(), FromXY(), ComputeDistrict() (+3 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, catch(), BuildMaterialLists(), ActivityTypeOption(), foreach(), if(), ObjectiveFilterOption(), OnPropertyChanged() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, OnUpdateToDb(), GetDebugInfo(), ExtractWithinRange(), OnLoadFromDb(), OnInsertToDb(), ToDictionary(), SetOnlineStatus() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, if(), Perpetuum, return(), IsPublic(), switch(), GetDefaultValue() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, OnRemoved(), GetTargets(), CorporationEffect, if(), Perpetuum.Zones.Effects, SetCorporationEid() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), if(), BackgroundProcess(), catch(), HandleRequest(), foreach() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, switch(), Perpetuum.Modules.EffectModules, AddProperty(), if(), SetupEffect(), ShieldGeneratorModule() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnEnlistTransaction(), OnPropertyChanged(), OnRollbackTransaction(), OnSaveToDb(), if(), BaseInfoToDictionary(), foreach() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Perpetuum.Bootstrapper.Modules, Load(), if(), foreach(), WeatherService(), ZonesModule (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, RealMaxSlotsPerCharacter(), GetFeeExtensionBonus(), InsuranceQuery(), GetFacilityInfo(), GetInsuranceDays(), GetSlotExtensionBonus(), GetTimeExtensionBonus() (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnHandleSocketException(), Disconnect(), if(), catch(), OnReceived(), OnProcessReceivedRawData(), while() (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, Perpetuum.Services.ProductionEngine, IsPrototypeDefinition(), IsItemResearchable(), GetResultingDefinitionFromCalibrationDefinition(), GetItemReserchLevelByCalibrationProgram(), GetPrototypePair(), GetProductionPriceModifier() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, InitProperties(), Perpetuum.Robots, UpdateRelatedProperties(), GetPropertyModifier(), CamouflageBonus(), CheckPowerGridForModule(), CheckCpuForModule() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, if(), CreateMessageToClient(), HandleRequest(), SocialConfirmPendingFriendRequest, using(), PerpetuumException() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, while(), Perpetuum.AdminTool.Translations, RemoveRow(), Save(), InvalidOperationException(), TryAddKey(), Load() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, SetRadiusOnTeleports(), foreach(), if(), Perpetuum.RequestHandlers.Zone, for(), HandleRequest() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.FittingPreset, GetFittingPresetRepository(), CorporationFittingPresetRepository(), SendAllPresetsToCharacter() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, if(), Encrypt(), GetCharacterFromEncryptedTicket(), CreateAndEncryptFor(), using(), ZoneTicket() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Beam(), Start(), Dispose(), Perpetuum.Zones.Beams, NewBuilder(), BeamExpiredCallback() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, return(), IsActive(), ProductionLine(), if(), GetDecalibratedEfficiencies(), LoadByProductionId(), SetRounds() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Delete(), UserZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, foreach(), Insert(), Update() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, OnSpawning(), GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, ExpireWave(), CheckMessage(), CheckReinforcements(), CheckState() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetWinnerPlantTypeBasedOnFertility(), foreach(), GetPlantInfoForClient(), GetSpreadingBasedWinnerPlantType(), for(), GetPlantRule() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateRow(), OnPropertyChanged(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, OnIsQueuedChanged() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, for(), if(), ReadBytes(), BinaryStream(), AppendGuid(), AppendInt(), AppendByteArray() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, if(), DeleteFromDb(), GetLocalPublicContainer(), WriteLog(), PaybackReward(), PaybackHalfCollateral(), TransportAssignment() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), ToString(), RemoveFlock(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), OnFlockAllMembersDead(), OnFlockAdded() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, Perpetuum.Modules, foreach(), OnError(), GetDamageBuilder(), ModifyValueByReactorRadiation(), OnAction(), AddProperty() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, if(), RefreshBeam(), SpawnRelic(), foreach(), UpdateRelics(), using(), AddRelicToZone() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, ToDictionary(), CreateFromDataRecord(), GetHashCode(), Perpetuum.Services.TechTree, GetEnablerExtension(), Extension(), Traverse() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, Vector2(), ToPosition(), Position(), GetNeighbours(), foreach(), Point(), for() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Decrypt(), Crypt(), for(), lock(), Perpetuum, Rc4InitializeByte() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, Perpetuum.Zones.Teleporting, CreateTeleportDescriptionFromRecord(), GetAll(), in(), Insert(), if() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, IsSelected(), GetOrLoadRobotForCharacter(), if(), LoadRobot(), GetRobot(), Perpetuum.Robots (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, JoinChannel(), IsDeconstructAllowed(), foreach(), AuthorizedCorpOfficers(), Perpetuum.Zones.PBS.DockingBases, OnEnterZone(), SetDeconstructionRight() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildIntrusionPacket(), Perpetuum.Zones.Scanning.Scanners, foreach(), GetRandomModifier(), if(), BuildReinforcePacket() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, UnregisterMapping(), RegisterMapping(), ToString(), PmpNatDevice(), GetSpecificMappingAsync(), GetExternalIPAsync(), catch() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PutPlantOrThrow(), PlaceConcreteOrThrow(), PlantSeedDeployer(), IsWallAmountMatch(), for(), CheckNonConcreteAndThrow(), IsPositionValidForPlantingOrThrow() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, ActiveCoreState(), EnergyStateFactory(), WarmUpCoreState(), IsHostileCorporation(), OnUpdate(), if(), PBSTurret() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, DequeueTerraformingOperations(), AffectedTile(), TerraformHandler(), EnqueueTerraformingOperation(), foreach(), if(), SendAffectedPositions() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, RemoveBonus(), ToDictionary(), ActiveBonuses(), foreach(), AddBonus(), MissionBonusCollector (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdateHostiles(), if(), CombatAI(), SetPrimaryUpdateDelay(), SetLockForHostile(), ProcessHostiles(), UpdatePrimaryTarget() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, foreach(), ExtensionPickItem(), AddRow(), Initialize(), HasDuplicates(), Perpetuum.AdminTool.NewRobot (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, Remove(), GetItems(), for(), GetNodes(), Perpetuum.Collections.Spatial, QuadTreeNode() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.20
Nodes (10): Item.cs, CanStackTo(), foreach(), if(), GetBasePropertyModifier(), CheckOwnerOnlyCharacterAndThrowIfFailed(), StackTo(), UpdateAllProperties() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, OnFirstLoaded(), OnReloadClick(), Perpetuum.AdminTool.Views, OnAddThresholdClick(), OnAddMemberClick(), InitializeComponent() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetAll(), Delete(), Get(), GetCommon(), Insert(), Update(), Perpetuum.Services.Sparks.Teleports (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOpenSettingsClick(), OnCommitClick(), Close(), catch(), InitializeComponent() (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoForArtifact(), foreach(), GenerateFakeInfoByChoosenPosition(), if(), PickClosestTerminalForProduction(), PickClosestMissionLocation(), GenerateFakeInfoWithSearchOriginAndRandom() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSector, ZoneSectorList(), foreach(), if(), Perpetuum.RequestHandlers, LoadAll() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, GetWallet(), walletFactory(), SubtractFromWallet(), TransferCredit(), Perpetuum.Accounting.Characters, if() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, MarketCleanUpService(), catch(), foreach(), if(), CleanUp(), Perpetuum.Services.MarketEngine (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, FinishedMissionsClearCache(), AddToFinishedMissions(), ResetFinishedMissionsOnServer(), GetFinishedPeriodicMissions(), GetSuccessfullyFinishedMissions(), if() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, Update(), Perpetuum, IRepository, Insert(), Delete(), GetAll() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, catch(), while(), foreach(), Flush(), if(), FileLogger() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.20
Nodes (10): Flock.cs, AddMember(), OnNpcCreated(), if(), Log(), Flock(), LootGenerator(), OnAllMembersDead() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, OnSummonSuccess(), Perpetuum.Zones.Eggs, IsHostileFor(), Initialize(), AcceptVisitor(), if() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, ExtensionPointActivator(), Activate(), CreditActivator(), PerpetuumException(), Perpetuum.Services.MarketEngine, SparkActivator() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, SendVolunteerStatusToMembers(), TakeOverCeoRole(), Perpetuum.Groups.Corporations, AddVolunteer(), GetVolunteer(), GetExpiredVolunteers() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, PerpetuumException(), OnBalanceUpdating(), OnCommited(), Perpetuum.Accounting, GetBalance(), if() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, IZoneConfigurationReader, Perpetuum.Zones, ToDictionary(), ZoneConfigurationReader(), ToString(), GetStorage() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, Write(), WriteLock(), TimeoutException(), if(), Dispose(), Perpetuum.Threading (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), HandleRequest(), SetItemName, Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.Zone.Containers (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.20
Nodes (10): Layer.cs, GetArea(), CopyAreaToByteArray(), fixed(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains, SetArea(), if() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Update(), Stop(), Start(), while(), OnMessageReceived(), Log(), AttachListener() (+2 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, OnReloadClick(), OnShowAllCategoriesClick(), while(), Perpetuum.AdminTool.Views, OnCategoryTreeSelectedItemChanged(), EntitiesView(), OnApplyCategoryClick() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, foreach(), CreateFromProgressUpdate(), CreateFromRecord(), GetRunningMissionsSql(), Init(), ToString(), SetCurrentTargetOrder() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, TradeAccept(), using(), Perpetuum.RequestHandlers.Trades, lock(), if(), HandleRequest() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewItem, RemoveModPropertyRow(), foreach(), RemoveAggModRow(), Initialize() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Perpetuum.Items.Templates, Update(), Insert(), DeleteByID(), Delete() (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, ExecutionTimeOf(), CreateUpdateProfiler(), action(), return(), Profiler, Perpetuum (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, RemoveUnit(), GetPlayer(), IZone, GetUnit(), Perpetuum.Zones, Enter() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, VisitAmmo(), GetAmmo(), UnequipAmmoToContainer(), ConsumeAmmo(), InitAmmo(), Perpetuum.Modules, AddChild() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, CreateTransaction(), action(), DbQueryFactory(), Query(), using(), Perpetuum.Data (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, Perpetuum.AdminTool.Entities, RefreshOriginalFromCurrent(), EntityDefaultSnapshot, ApplySnapshot(), EntityDefaultRow(), CreateNew() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, IsSet(), if(), Bit(), AttributeFlagsCatalog(), foreach() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, PackItems, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, OnOnlineStatusChanged(), OnConstructionLevelChanged(), if(), ForceDeconstruct(), OnOrphanedStateChanged(), SetOnlineStatus(), SetToDeconstruct() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, using(), OnUpdate(), OnBeforeRemovedFromZone(), SetTurretType(), Save(), Perpetuum.Zones.RemoteControl, IsHostileFor() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifacts(), DeleteArtifact(), DeleteArtifactsByMissionGuid(), GetArtifactLoots(), ArtifactRepository(), GetArtifactInfo() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), using(), UnpackItems, CheckFieldTerminalRange(), CheckContainerType() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToIntArray(), LoadAllAsync(), if(), ToInt(), Perpetuum.AdminTool.Templates, RobotTemplateEditorRepository() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, if(), Perpetuum.Services.Relay, RelayInfoBuilder(), RelayInfo, ToDictionary(), Factory() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonTier, SeasonObjective, Perpetuum.Services.Seasons, SeasonLeaderboardReward, SeasonCharacterPoints, Season (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, Start(), StopAndDispose(), Stop(), Perpetuum.Players, IsUpdateValid(), foreach(), EnqueueMove() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, BlockingInfo(), DrawEnvironmentForDecor(), CleanBlockingByDefinition(), CleanEnvironmentByUnit(), DrawBlockingByDefinition(), DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentByUnit() (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, return(), SetParameters(), Timeout(), using(), ExecuteSingleRow(), DbConnectionFactory(), ExecuteNonQuery() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, OnError(), AddProperty(), if(), OnApplyingEffect(), CanApplyEffect(), RemoteSensorBoosterModule() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, RemoveConfigRow(), HasDuplicateConfigColumns(), LoadFromClone(), Initialize(), if(), Perpetuum.AdminTool.NewItem (+2 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository(), Remove(), GetAll(), GetAllByAccount(), NotImplementedException(), Get() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, Perpetuum.Zones.Scanning.Results, ToDictionary(), ToScanResult(), return(), Create(), MineralScanResultItem() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, PBSActiveObjectAction(), ToDictionary(), Perpetuum.Zones.PBS.CoreTransmitters, if(), PBSCoreTransmitter(), AcceptVisitor() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, Perpetuum.Groups.Corporations.Applications, ToDictionary(), GetCorporationApplications(), GetApplicationsByCharacter(), foreach(), DeleteAll() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, SimulateFitting(), PowerGridProperty(), if(), CalculateValue(), foreach(), CpuProperty(), AddProperty() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, using(), foreach(), BuildScanOneTileResultPacket(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, if() (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, ToString(), ReferenceEquals(), IsActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, SetActivePresence(), SapAttackerPresence() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.22
Nodes (9): Mission.cs, InitIssuer(), Mission(), LoadIssuer(), switch(), if(), GenerateMissionFromRecord(), ArgumentOutOfRangeException() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), GetEffectiveRateLabel(), OnPropertyChanged(), OnPointsPerUnitChanged(), if(), OnActivityTypeChanged() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SetOwner(), SaveToDb(), Perpetuum.Zones.Intrusion, ToDictionary(), IntrusionSiteInfo(), if() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, if(), Perpetuum.Services.MissionEngine.MissionStructures, SimpleSwitch, Use(), CreateSuccessBeam(), CanUseAndCheckError() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, RemoveRow(), LoadFromClone(), AddRow(), Initialize(), HasDuplicateFields(), foreach() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, Perpetuum.AdminTool.Editing, if(), foreach(), RawSqlChange(), BuildInsert(), BuildDelete() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, Factory(), CombatSummary(), switch(), ToDictionary(), if(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, Perpetuum.Zones.Terrains, ClearPlantsCircle(), CreateGarden(), ClearConcreteCircle(), action(), foreach(), SetConcreteCircle() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiersDictionary(), Perpetuum.Zones.Effects, GetEffectDefaultModifiers(), GetEffectInfo(), GetEffectInfosDictionary(), EffectHelper() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, RecalculatePricesAndRenewOrdersAsync(), MarketAutoOrdersManager, Stop(), Update(), Start(), Perpetuum.Services.MarketEngine, ConsolidateStatistics() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, GetTimeRemained(), GetBonus(), EndEvent(), SetEvent(), Stop(), Start(), Update() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, while(), Update(), Perpetuum.Threading.Process, catch(), AsyncProcess(), if() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshEntitiesAsync(), RefreshAllAsync(), LookupCache, Perpetuum.AdminTool.Common, foreach(), while() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, string(), GetHashCode(), FromObject(), FromDictionary(), IsEmpty(), Perpetuum.GenXY, ToString() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Write(), if(), PlayerDeathLogger(), Perpetuum.Players, NpcDeathLogEvent, GetHistory() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, GoodiePackHandler(), foreach(), for(), CreateFromRecord(), Redeem(), RedeemableItemInfo(), if() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, SeasonsView(), OnReloadClick(), InitializeComponent(), if(), OnLoaded(), RequestBack() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialInfo(), Perpetuum.Zones.Terrains.Materials, CreateFromDbDataRecord(), foreach(), if(), GenerateRareMaterials() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, IZoneEnterQueueService, SendReplyCommand(), RemovePlayer(), LoadPlayerAndSendReply(), Perpetuum.Zones, EnqueuePlayer() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): LandMine.cs, LandMine, AcceptVisitor(), IsInRangeOf3D(), GetNoticedUnits(), Perpetuum.Zones.LandMines, UpdateUnitVisibility(), OnUnitsFound() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, if(), GetLogEventRecords(), CreateLogEventFromRecord(), GetAll(), values(), WriteLog() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), CreateLoots(), Perpetuum.Zones.Artifacts.Scanners, ArtifactScanner(), foreach(), if() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, catch(), EconomySinkEffectivenessViewModel(), CanRefresh(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), foreach() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, Perpetuum.Zones.PBS.ProductionNodes, PBSResearchLabEnablerNode, PBSRepairEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSMillEnablerNode, PBSCalibrationProgramForgeEnablerNode (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone, foreach() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IsBanned(), GetBannedCharacters(), IChannelBanRepository, Ban(), UnBanAll(), Perpetuum.Services.Channels (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, if(), GetAllDefaultCorporationEid(), GetAllianceEidByRace(), GetIndustrialCorpByAlliance(), GetAllianceEidByPostFix(), IsCorporationDefault(), LoadAllianceInfo() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Perpetuum.Services.Channels, Delete(), Channel(), GetAll(), ChannelRepository(), Insert() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnAction(), OnError(), if(), AcceptVisitor(), Perpetuum.Modules, OnRepair() (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, GetRegisteredMembers(), DeleteRegisteredMembers(), ClearMembersFromSql(), foreach(), Perpetuum.Zones.ProximityProbes, WriteRegistersToDb() (+1 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, UpdateProperty(), switch(), GetDamageBuilder(), ApplyEffectModifiers(), CheckAccuracy(), CalculateValue(), AcceptVisitor() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, foreach(), MarketAddCategory(), Perpetuum.RequestHandlers.Markets, using(), switch(), HandleRequest() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker(), Perpetuum.Items, Visit(), CheckItemEnablerExtensions(), CheckExtensions(), Check() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthenticateAsync(), ToSha1(), catch(), if(), AuthOutcome, Perpetuum.AdminTool.Data (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, ToString(), PBSStandingController(), IStandingController, AddStandingInfoToDictonary(), if(), IHaveStandingLimit (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, IPAddressesProvider, DnsAddresses(), IPAddresses(), GatewayAddresses(), UnicastAddresses(), ipExtractor() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), DirectionToVector(), ReverseTensionedEaseInEaseOut(), DistanceFalloff(), DistanceFromLineSegment(), Perpetuum, Vector2() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, SparkTeleportUse(), CheckExtensionLevelAndThrowIfFailed(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Sparks, HandleRequest() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, Perpetuum.Accounting.Characters, GetBalance(), CharacterWallet(), OnCommited(), OnBalanceUpdating(), switch() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, Equals(), HasFlags(), ClearAllConcrete(), SetFlags(), TerrainControlInfo, return() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, GetResearchLevel(), GetResearchLevelByDefinition(), ResearchKit(), Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), if() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, using(), GetTeleportDescription(), CreateTeleportStrategy(), Perpetuum.RequestHandlers.Zone, HandleRequest(), GetTeleport(), VisitMobileWorldTeleport() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, ToGenxyString(), Set(), return(), EntityDynamicProperties, Contains(), Clear(), Remove() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, BuildPath(), while(), if(), CoveringAI(), UpdateMovement(), foreach(), PruneInactiveHostiles() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneRemoteRepairAmount(), Initialize(), ModifyDroneDamage(), ModifyDroneMiningAmount(), ModifyDroneHarvestingAmount(), ModifyDroneArmorMax(), Perpetuum.Items.Ammos (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, TerrainsModule, if(), Load(), foreach(), switch(), Perpetuum.Bootstrapper.Modules (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, CreateItemShopEntryFromRecord(), Buy(), GetEntry(), EntriesToDictionary(), foreach(), ItemShopEntry(), Perpetuum.Services.ItemShop (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, if(), AcceptVisitor(), CreateInteractionBeam(), CreateSuccessBeam(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), PerpetuumException(), Create(), if(), foreach(), Perpetuum (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Perpetuum.Zones.NpcSystem.AI, ToAggressorAI(), Update(), ToHomeAI(), if(), IdleAI() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, if(), ChannelLogger(), Perpetuum.Bootstrapper.Modules, LoggersModule, LoggerCache(), Load() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), return(), if(), AcceptVisitor(), FillBufferWithCurrentAltitude(), DoTerraform(), ProcessAreaHelper() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, LoadAsync(), AutoMarketViewModel(), catch(), CanRefreshNow(), Perpetuum.AdminTool.ViewModels, RefreshNow() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, SeasonsViewModel(), OnShowPackagesChanged(), ShowSeasons(), Perpetuum.AdminTool.ViewModels, if(), foreach(), BackToList() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, UpdateMovement(), foreach(), EnsureLock(), RunSupportModules(), SupportAI(), if(), BuildPath() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, MembersCount(), SpawnAllMembers(), GetMembers(), Perpetuum.Zones.NpcSystem.Flocks, GetFlock(), foreach() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), SetFriendSocialState(), Perpetuum.Services.Social, ICharacterSocial, GetFriendSocialState(), GetFriends() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetAllSchoolExtensions(), GetRobotComponentExtensionBonus(), GetExtensions(), GetAllSparkExtensions(), GetAllMajorExtensions(), foreach() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, if(), WriteLog(), TryGetNode(), RunAction(), GetNodesByArea(), foreach(), AddNode() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, return(), ZoneSmooth, Perpetuum.RequestHandlers.Zone, foreach(), CalculateBufferOffset(), if() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonSnapshot, SeasonRow(), Perpetuum.AdminTool.Seasons, CreateNew(), if(), ApplySnapshot() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, RawSqlChange(), BuildInsert(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges(), foreach() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, PBSMakeConnection, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using(), if(), foreach() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, RandomizeDirection(), Visit(), OnMineralScanned(), if(), foreach() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, WarmUpEnergyState(), PBSHighwayNode(), ActiveEnergyState(), if(), foreach(), EnergyStateFactory(), Enter() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, IsActivePresence(), SetActivePresence(), ReferenceEquals(), NpcReinforcementWave() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), GetHashCode(), Equals(), if(), EffectToken(), Perpetuum.Zones.Effects (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Start(), RefreshQueue(), Update(), Perpetuum.Services.Relay, Stop(), EnqueueAccount(), catch() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), CreateItem(), GetTargetContainer(), CreateItemRequestHandler() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SetStanding(), StandingHandler(), SendStandingDataChangedToHosts(), StandingsHolder(), if(), GetOrAddStandingHolder(), foreach() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdateUnitVisibility(), switch(), OnUnitLockStateChanged(), Perpetuum.Zones.NpcSystem, SelectOptimalLockTargetFor(), OnUnitEffectChanged(), OnUnitVisibilityUpdated() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, ToString(), GenerateArtifactInfo(), Perpetuum.Zones.Artifacts, NonPersistentArtifactInfo(), if(), DynamicArtifactInfo() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategoryAndLevel(), Perpetuum.Services.MissionEngine, IsRandomMissionAvailable(), IsConfigMissionAvailable(), IsMissionRunningWithThisCategory(), GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, ComputeBulkChanges(), BuildInsert(), BuildDelete(), RawSqlChange(), Perpetuum.AdminTool.Editing, if() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, TransactionLogEventBuilder, SetInvolvedCharacter(), SetCreditBalance(), Perpetuum.Common.Loggers.Transaction, SetCreditChange(), Build(), SetCharacter() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, FormatConfigValue(), RawSqlChange(), Perpetuum.AdminTool.NewItem, foreach(), if(), AppendEntityInsert() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), Perpetuum.Modules.EffectModules, if(), GetProperties(), CreateEffect(), EccmModule() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, SetupMessageSender(), ToCorporation(), WithError(), ToCharacters(), SetCommand(), MessageBuilder(), if() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, Perpetuum.Services.Trading, if(), ClearTrade(), GetTrade(), AddTrade() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateLeader(), DeleteMember(), InsertMember(), GetGangIDByMember(), IGangRepository, Perpetuum.Groups.Gangs (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, OnCompleted(), OnNext(), OnError(), IEventProcessor, NotImplementedException(), HandleMessage() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, SaveBitmapHelper(), CreatePassableBitmap(), if(), Perpetuum.Zones, SaveBitmap(), CreateBitmap() (+1 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, DeletePortMapAsync(), CreatePortMapListen(), CreatePortMapAsync(), NotSupportedException(), InternalCreatePortMapAsync(), MappingException(), while() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, CreateWithRandomEID(), PublicContainer, return(), if(), GetOrThrow(), Perpetuum.Containers (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, DirectMessenger(), ChatEcho(), NpcChatEcho(), Perpetuum.Services.EventServices, if(), using() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ProductionLiveComponent, IsSkipped(), ProductionComponent(), EffectiveAmount(), Perpetuum.Services.ProductionEngine, ToDictionary() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, IRelicManager, GetRelicListDictionary(), ForceSpawnRelicAt(), Update(), Start(), Stop() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, foreach(), CreateRelicLootFromRecord(), IRelicLoot, HasValidLoots(), Perpetuum.Services.Relics, RelicLootReader, GetRelicLoots() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), if(), OnCancelClick(), OnDoubleClick(), OnOkClick() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Update(), IntervalTimer(), if(), IsPassed(), Perpetuum.Timers, Reset() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), PrepareDeliverOneAssignment(), using(), TransportAssignment(), foreach(), AdministerDelivery(), catch() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, ApplyEffect(), OnEnterZone(), SetDespawnTime(), OnUpdate(), foreach(), Perpetuum.Zones.FieldEffectGenerators, GetTargetUnits() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanging(), OnPropertyChanged(), Update(), OnAfterPropertyChanging(), SetValue(), CalculateValue(), if() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, OnUpdate(), CheckDeploymentAndThrow(), foreach(), OnEnterZone(), ApplyEffect(), GetTargetUnits(), SetDespawnTime() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, EntityDetailViewModel(), RemoveSelectedStat(), OnRowChanged(), Save(), Perpetuum.AdminTool.ViewModels, AddStat(), EnqueueDelete() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, if(), CreateFrom(), FittingPreset(), ToDictionary(), ToGenxyString(), Perpetuum.Robots.Fitting (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, UnBanAll(), IsBanned(), GetBannedCharacters(), UnBan(), ChannelBanRepository, Perpetuum.Services.Channels (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, if(), foreach(), RawSqlChange(), ComputeBulkChanges(), Perpetuum.AdminTool.Editing, BuildDelete() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), ContainerMover, ContainerFinder() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, foreach(), AuraEffect, EffectTargetSelector(), ToString(), OnTick(), Perpetuum.Zones.Effects, OnRemoved() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, foreach(), AcceptVisitor(), CheckConsistency(), CoinQuantity(), LoadIssuer(), ToString(), Perpetuum.Services.MissionEngine.Missions (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, CreateRobotTemplateRelationFromRecord(), RobotTemplateRelations(), foreach(), Get(), GetAll(), Perpetuum.Items.Templates (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.22
Nodes (9): Lock.cs, Lock(), Cancel(), AcceptVisitor(), Perpetuum.Zones.Locking.Locks, Start(), Update(), switch() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, Perpetuum.Services.ProductionEngine, GetQueryDictionary(), WriteSessionToSql(), ReprocessSession(), Factory(), AddMember() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CreateReportData(), if(), SaveParticipantsToDb(), Save(), foreach(), Perpetuum.Zones.CombatLogs (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): Gate.cs, UseGateWithCharacter(), Gate(), for(), if(), HasAccess(), OpenOrClose(), DeleteAndCleanUp() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), catch(), AutoMarketConfigViewModel(), LoadAsync(), if() (+1 more)

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, OnCommited(), GetBalance(), OnBalanceUpdating(), CorporationWallet(), SetBalance(), Perpetuum.Groups.Corporations

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), SendRobotTemplateListWhenTransactionCompleted(), if(), HandleRequest(), RobotTemplateAdd(), Perpetuum.RequestHandlers.RobotTemplates

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, CheckCapacityAndThrowIfFailed(), AcceptVisitor(), AddItem(), PerpetuumException(), Perpetuum.Containers, GetMaximalQuantity(), LimitedCapacityContainer

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), Perpetuum.RequestHandlers.Gangs, PerpetuumException(), HandleRequest(), GangSetLeader(), if()

### Community 610 - "Entity (Community 610)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, RemoveProcess(), AddProcess(), Perpetuum.Threading.Process, UpdateLoop(), Stop(), while(), Start()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): Robot.cs, GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach(), InitComponents(), StopAllModules(), ResetTimer(), if()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, Update(), TimeTracker(), ToString(), Reset(), Extend(), Perpetuum.Timers

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, lock(), DequeueAccountInfo(), if(), SendQueueInfoToWaitingClients(), while(), SignInInfo(), LoginQueueService()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, if(), OptimalRangeProperty(), Perpetuum.Modules.ModuleProperties, ApplyEffectModifiers(), AddEffectModifier(), CalculateValue()

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), using(), PerpetuumException(), ZonePutPlant

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, catch(), DisplayException(), if(), foreach()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), if(), HandleRequest(), AddSafeSpawnPoint()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, Clamp(), if(), IsApproximatelyEqual(), return(), Mix(), IsZero(), IsInRange()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, if(), AcceptVisitor(), WeightInfo(), PickRandomItem(), Perpetuum.Items, LotteryItem()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcements(), Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcementsRepository, CreateNpcBossAddSpawn(), CreateFromRecord(), CreateOreNPCSpawn()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportPlayerValidator(), if(), switch(), VisitMobileTeleport(), VisitTeleport(), ValidatePlayer(), TeleportUse()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Visit(), Perpetuum.Zones.Scanning.Scanners, using(), foreach(), BuildScanArtifactResultPacket(), CreateArtifactScanner()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, CheckTradersAndThrowIfFailed(), catch(), TradeBegin(), if(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), ZonePlaceWall, Perpetuum.RequestHandlers.Zone, if(), for(), HandleRequest()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, foreach(), GenerateNoise(), RandomWalkMineralNodeGenerator(), while(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, if()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies, if(), DoTeleportAsync(), DoTeleport(), Factory()

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest(), using(), while(), StartMission(), StartAsync()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResult(), ToItem(), ToPacket(), ToString()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, return(), SendInsuranceListToCharacter(), IsInsured(), InsuranceHelper(), if(), DeleteInsurance(), DeleteAndInform()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Perpetuum.Zones.Movements, if(), SelectRandomDirection(), Start(), Update(), RandomMovement()

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, MineDetectorModule(), AddProperty(), AcceptVisitor(), if()

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, AnonymousProcess(), Create(), Start(), Update(), Stop(), Perpetuum.Threading.Process

### Community 626 - "Entity (Community 626)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, InfiniteBoxContainer, return(), Perpetuum.Containers, Create(), AcceptVisitor(), if()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, SetFriendSocialState(), GetFriends(), GetFriendSocialState(), RemoveFriend(), foreach(), Perpetuum.Services.Social, ToDictionary()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Perpetuum.Common, ICentralBank, CentralBank, AddAmount(), Update(), SubAmount()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), PerpetuumException(), if(), GangDelete(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 619 - "Entity (Community 619)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, if(), using(), HandleRequest(), FittingPresetApply(), foreach()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, foreach(), if(), Update(), WriteRobotPrices(), Perpetuum.Services.MarketEngine, MarketRobotPriceWriter()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): Effect.cs, AppendToStream(), EffectEventHandler(), EffectFactory(), OnTick(), ApplyTo(), Update(), Perpetuum.Zones.Effects

### Community 661 - "Entity (Community 661)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, using(), if(), HandleRequest(), foreach(), MineralScanResultMove

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers, MineralScanResultDelete

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, TimerAction(), Update(), if(), CreateWithRandom(), _action(), Perpetuum.Timers

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ISplittableLootGenerator, Perpetuum.Services.Looting, GetGenerators(), Generate(), ILootGenerator, GetInfos()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Factory(), EnqueueProgressInfo(), DeliveryHelper(), AddKeys(), Perpetuum.Services.MissionEngine.MissionTargets, if()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, PerpetuumException(), using(), if(), HandleRequest(), GangSetRole(), Perpetuum.RequestHandlers.Gangs

### Community 721 - "Entity (Community 721)"
Cohesion: 0.25
Nodes (8): Mapping.cs, Open.Nat, GetHashCode(), IsExpired(), Equals(), switch(), ToString(), ShoundRenew()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), PerpetuumException(), if(), HandleRequest(), GangLeave(), Perpetuum.RequestHandlers.Gangs

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, if(), Perpetuum.AdminTool.Common, Convert(), ConvertBack()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, UnitVisibility(), Perpetuum.Units, ResetLineOfSight(), if(), GetLineOfSight(), ExpiringLosHolder()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnIsLoadingChanged(), catch(), AutoMarketOrdersViewModel(), OnCategoryFilterChanged(), Translate(), Perpetuum.AdminTool.ViewModels, RefreshAsync()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), Perpetuum.AdminTool.ViewModels, AddAutoMarketItemViewModel(), foreach(), if(), MatchesFilter()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged(), LoadFromClone(), OnCategoryFlagsChanged(), BasicPanelViewModel(), SuggestName(), SuggestDescriptionToken()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, Perpetuum.Zones.DamageProcessors, CalculateAbsorbedDamage(), foreach(), CalculateKersValue(), while(), TakeDamage(), ProcessFirstDamage()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), using(), Perpetuum.RequestHandlers.Markets, foreach(), HandleRequest(), if()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, LoadZoneSpawnPicksAsync(), LoadAllAsync(), while(), PresenceLoad, PresenceRepository(), Perpetuum.AdminTool.Npc

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, GetAll(), Delete(), Perpetuum.Services.Channels, Insert(), Update(), IChannelRepository

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, return(), Upsert(), public(), if(), DiscordPinStateRepository, Perpetuum.Services.EventServices

### Community 695 - "Entity (Community 695)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Services.Weather, Perpetuum.Zones

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), if(), AddSetMemberWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, OnAddClick(), InitializeComponent(), NpcLootView(), OnSaveClick(), while(), Perpetuum.AdminTool.Views, OnReloadClick()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddPresenceRowWindow(), foreach(), OnAddClick()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, SetComponentsFromRunningTargets(), OnInsertToDb(), CollectComponentsFromIndustrialMissions(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, ToDictionary(), SetTargetDefinition(), ToString()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, Perpetuum.RequestHandlers.Missions, RecordToMissionHistory(), MissionLogList, GetMissionLog(), HandleRequest(), if()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationRow(), RefreshOriginalFromCurrent(), CreateNew(), ApplySnapshot(), RobotTemplateRelationSnapshot, Perpetuum.AdminTool.Templates

### Community 665 - "Entity (Community 665)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Perpetuum.Data, GetValue(), Commit(), Transactional, Rollback(), SetValue(), Prepare()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.25
Nodes (8): Coin.cs, PerpetuumException(), RemoveFromContainer(), Perpetuum.Services.ItemShop, if(), AddInfoToDictionary(), CreateASICoin(), CreateTMCoin()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromTime(), FromCurrentTime(), Perpetuum.Services.Daytime, if(), GetDayState(), GameTimeInfo()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), WriteLogEventToDb(), GetHistory(), Factory(), CorporationLogger(), Perpetuum.Groups.Corporations.Loggers

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, foreach(), AddSetThresholdViewModel(), Perpetuum.AdminTool.ViewModels, if(), MatchesFilter(), OnFilterTextChanged()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks, Update(), LoadAllConfig(), Insert(), foreach(), Get()

### Community 663 - "Entity (Community 663)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, Load(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), TryAddKey(), TranslationsViewModel(), TryAddLanguage(), Save()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, GetHashCode(), Equals(), ExtensionBonus(), Perpetuum.Services.ExtensionService, ToDictionary(), if()

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, Perpetuum.Modules, RemoteControlledHarvesterModule(), OnAction(), AcceptVisitor(), DoHarvesting(), if()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, foreach(), ApplySetEffect(), Update(), SetBonusEffectApplicator, if(), Perpetuum.Robots.EquipmentSets

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, if(), Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult(), EquipmentSetBonusCalculator(), Compute(), foreach()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, CleanUp(), MissionForceAbort(), ProductionAbort(), if(), Perpetuum.Accounting.Characters, CharacterCleaner()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, CheckContainerType(), using(), StackItems, HandleRequest(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, SetupEffect(), TargetBlinderModule(), if(), AddProperty(), AcceptVisitor(), Perpetuum.Modules.EffectModules

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, foreach(), ComposeValue(), BitItem(), AttributeFlagsPickerViewModel(), Perpetuum.AdminTool.ViewModels, if()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, ClearVolunteer(), AddVolunteer(), catch(), Perpetuum.Groups.Corporations, using(), TakeOverCeoRole(), GetVolunteer()

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, using(), KioskSubmitItem, if(), HandleRequest()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, InitializeComponent(), AddFlockRowWindow(), foreach(), Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, while(), PriorityQueue(), TryDequeue(), if(), Enqueue(), Perpetuum.Collections

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, if(), HandleRequest(), CorporationRentHangar(), using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), return(), IsNullOrEmpty(), default(), action(), for(), Perpetuum

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, InitializeComponent(), if(), AddAutoMarketItemWindow(), Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick()

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Format(), ChatLogFormatter, ChatLogEvent(), ChatLoggerFactory(), LogMessage(), Perpetuum.Common.Loggers

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Entry(), Describe(), CategoryFlagsCatalog(), if(), foreach()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, Perpetuum.Services.MissionEngine.MissionStructures, using(), OnPeriodOver(), CreateSuccessBeam(), catch(), AcceptVisitor(), CreateInteractionBeam()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, CreateInteractionBeam(), CanUseAndCheckError(), CheckErrorAndOmitSwitchActive(), Perpetuum.Services.MissionEngine.MissionStructures, Use(), MissionSwitch(), GetUseResult()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, EnqueueMissionEventInfoLocally(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), MissionHandler(), SignalParticipationAsync(), foreach(), if()

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, if(), Get(), CharacterExtensions(), Clear(), Perpetuum.Services.ExtensionService, Remove()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, in(), ContainerLogEntry, and(), ClearLog(), Perpetuum.Containers, SaveToDb(), LogsToDictionary()

### Community 611 - "Entity (Community 611)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, return(), SystemContainer(), Perpetuum.Containers.SystemContainers, GetByName(), AcceptVisitor(), if()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), Visit(), PerpetuumException(), if(), GetRaceSpecificCoinDefinition(), GetSolvableRandomMissionsAtLocation(), MissionLocation()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, GetAngle(), for(), IsInRange(), LineTo(), Perpetuum, if()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), Perpetuum.Zones.Teleporting, TeleportDescription, IsValid(), GetRandomTargetPosition(), if()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Delete(), Add(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Update(), GetAll(), NpcSafeSpawnPointsRepository()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences, Update(), OnPresenceExpired(), LoadAll(), Factory(), GetPresences()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, GetStrategy(), IndustrialTargetSelectionStrategy(), TargetRichestTile(), TryInvokeStrategy(), TargetRandomTile(), TargetPoorestTile()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckFieldTerminalRange(), CheckContainerType()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, if(), for(), foreach(), ProcessStuff(), ProcessEnquedAreas(), Init(), PBSHighwayHandler()

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, SparkTeleportSet(), PerpetuumException(), using(), HandleRequest(), if(), Perpetuum.RequestHandlers.Sparks

### Community 628 - "Entity (Community 628)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, GetNextArtifactType(), GenerateArtifacts(), foreach(), FindArtifactPosition(), while(), HasArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, FindPositionWithinIsland(), Find(), Perpetuum.Zones.Finders.PositionFinders, RandomPassablePositionFinder(), while(), if()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), AddSetThresholdWindow(), if(), OnAddClick()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, Get(), CreateRobotTemplateFromRecord(), if(), RobotTemplateReader, Perpetuum.Items.Templates, GetAll()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, Update(), ToActiveAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), Exit(), SelectPrimaryTarget()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, if(), foreach(), PlantRuleLoader(), Perpetuum.Zones.Terrains.Materials.Plants, LoadPlantRulesWithOverrides(), LoadRuleByName()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, return(), Perpetuum.Zones.Terrains, SetValue(), OnAltitudeAreaUpdated(), if(), CalculateSlope(), OnAltitudeUpdated()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, TradeSetOffer(), Perpetuum.RequestHandlers.Trades, lock(), HandleRequest(), catch(), CheckTradersAndThrowIfFailed()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithFalloff(), WithSourcePosition(), WithOptimalRange(), WithDamage(), WithAttacker(), if(), WithExplosionRadius()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, GetAll(), foreach(), Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetDestinationZones(), IMobileTeleportToZoneMap

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, Perpetuum.RequestHandlers.TechTree, TechTreeDonate(), using(), HandleRequest(), foreach(), if()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, Get(), Delete(), CreateVolunteerCEOFromRecord(), Perpetuum.Groups.Corporations, NotImplementedException(), Update(), Insert()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), Perpetuum.Modules, IndustrialRemoteControllerModule(), CreateAndConfigureRcu(), AddProperty(), if()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, GetValue(), GetArea(), SetArea(), SetValue(), Perpetuum.Zones.Terrains, ILayer

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), Perpetuum.EntityFramework, ForceUpdate(), DeleteTree(), DeleteTreeButNotRoot(), foreach()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, if(), Add(), GetByAccount(), GetByCharacter(), Stop(), SessionManager(), OnSessionAdded()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitTerrainLock(), VisitUnitLock(), ILockVisitor, LockVisitor, VisitLock(), Perpetuum.Zones.Locking

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Equals(), AcceptVisitor(), ToString(), UnitLock(), if(), Perpetuum.Zones.Locking.Locks

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, Perpetuum.Units.ItemProperties, switch(), SpeedMaxProperty(), if(), CalculateValue(), IsRelated()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Perpetuum, Remove(), GetAll(), Get(), CachedReadOnlyRepository(), NotImplementedException()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OnUpdate(), DoDecay(), if(), Perpetuum.Zones.Intrusion, OutpostDecay(), ResetDecayTimer()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, MissionSpotStat(), MissionSpot(), GetTerminalPositionsFromZone(), GetRandomPointSpotsFromTargets(), foreach(), GenerateMissionSpotsFromPositions(), if()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, ScanItems(), if(), BuildScanResultPacket(), foreach(), OnTargetScanned(), Perpetuum.Zones.Scanning.Modules

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), AddProperty(), EnergyDispersionModule(), EnergyDispersionEventArgs(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Stop(), InterzonePresenceManager(), foreach(), Start(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), ToCharacters(), SendPacket(), Perpetuum.Players.ExtensionMethods, foreach(), SendEndProgressBar()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, return(), SimpleTileTerraformingOperation(), ProduceDirection(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, if()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, InsuranceDescription, if(), ToString(), Perpetuum.Services.Insurance, InsurancePayOut(), PayOut()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, if(), HandleRequest(), ZoneDecorDelete, using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 800 - "Entity (Community 800)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, ProductionCost, ProductionCostReader(), Perpetuum.Services.ProductionEngine, GetProductionCostModByED(), GetProductionCostByED(), IProductionCostReader

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, foreach(), DeleteRelatedExtensions(), Spark, ToDictionary(), Perpetuum.Services.Sparks, SetRelatedExtensions()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, if(), foreach(), BlurTerraformingOperation(), AcceptVisitor(), Perpetuum.Zones.Terrains.Terraforming.Operations, ProduceDirection()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, Delete(), Add(), ISafeSpawnPointsRepository, GetAll()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository(), while(), RecalculateAsync(), Perpetuum.AdminTool.Economy

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitGravelLayer(), VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), GenerateMineralNode(), if()

### Community 775 - "Entity (Community 775)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, Perpetuum.AdminTool.ViewModels, CanRefresh(), EconomyNicFlowViewModel(), catch(), TotalIn(), var(), RefreshAsync()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, Perpetuum.Zones.Teleporting.Strategies, if(), TeleportWithinZone(), Factory(), DoTeleportAsync(), catch()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, HandleRequest(), foreach(), ReturnCorporationOwnderItems(), using(), Perpetuum.RequestHandlers, if()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, ToDictionary(), RemoveFromCache(), GetAnyInfoDictionary(), Get(), LoadCorporateInfo(), FlushCache(), Perpetuum.Groups.Corporations

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetFacilityInfo(), foreach(), GetAdditiveComponent(), GetMaterialMultiplier(), Perpetuum.Services.ProductionEngine.Facilities, return(), GetMaterialExtensionBonus()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUpdate(), Perpetuum.Zones.NpcSystem, OnUnitTileChanged(), OnEnterZone(), AddLock(), AcceptVisitor(), OnUnitEffectChanged()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, while(), PlantPhase, ToDictionary(), IsBlocking(), GetNextState(), if(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Load(), if(), switch(), return(), NpcsModule, Perpetuum.Bootstrapper.Modules

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, using(), Perpetuum.RequestHandlers, RedeemableItemRedeem(), HandleRequest(), foreach(), if()

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, Perpetuum.AdminTool.ViewModels, ConnectionSettingsViewModel(), BuildSnapshot(), var(), TestAsync(), Save()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, Unequip(), while(), switch(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), SetRenewRequired(), SetupEffect()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, PerpetuumException(), Perpetuum.RequestHandlers, Undock, HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, Perpetuum.Units, UnitProperty(), foreach(), CalculateValue(), IsRelated(), if()

### Community 769 - "Entity (Community 769)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, AppendTopScoresToPacket(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), RemovePlayerInfo(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), OnUpdate()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), Perpetuum.Zones.Terrains, BlockingInfo(), Equals(), HasFlags(), return()

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, TrainingDockingBase(), return(), if(), AcceptVisitor(), GetTrainingCorporation(), Perpetuum.Zones.Training

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, KillingBlowEventArgs, DemobilizerEventArgs, CombatEventArgs, DamageTakenEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors

### Community 754 - "Entity (Community 754)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), ReloadItems(), AcceptVisitor(), AddItem(), Perpetuum.Robots, RelocateItem()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, SessionCountWriter(), Perpetuum.Services.Sessions, Update(), WriteSessionCountToDb(), Start(), Stop()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), AppendToPacket(), LootItem(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, SetupEffect(), TargetPainterModule(), Perpetuum.Modules.EffectModules, if(), AcceptVisitor(), AddProperty()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, PerpetuumException(), CorporationVolunteerForCeo(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), using()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, if(), CalculateMaterialAndTimeEfficiency(), CalculateFinalResearchTimeSeconds(), EndResearch(), return(), PerpetuumException(), LoadItemAndResearchKit()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, RampSample, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, MixValues(), PerpetuumException()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SetOutpost(), PopRelic(), SAPRelic, if(), BuildAndAddToZone(), Perpetuum.Services.Relics

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), return(), IsAdminOrGm(), IsAny(), IsAnyPrivilegeSet(), Perpetuum

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Start(), catch(), Perpetuum.Accounting, foreach(), Update(), using(), Stop()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, MissionTargetRewardCalculator(), Log(), if(), PayReward(), PayAsMineral(), PayQuantityAndReward(), PayAsArtifact()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, Perpetuum.Zones.Decors, ToDictionary(), GetServerPosition(), FindQuaternionRotationAndMirror(), DecorDescription, FindQuaternionRotation(), GetHomogeneousPosition()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, HandleRequest(), ActivityEvent(), MarketBuyItem(), Perpetuum.RequestHandlers.Markets, using(), if()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, CreateUnit(), catch(), ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, if(), GetAll()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, AppendTopScoresToPacket(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion, IncrementPlayerScore(), OnModuleUse()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks, SparkSetDefault(), using(), if()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, return(), Perpetuum.AdminTool.Packages, while(), MatchesAnyRoot(), GetTierLabel(), CategoryFlagsMask(), BuildFilteredList()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, PartRef(), ParsePartIds(), ExportAsync(), var(), while(), return(), Perpetuum.AdminTool.Export

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnSpawned(), IRoamingPresence, Log(), RoamingPresence(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, OnCancelClick(), if(), InitializeComponent(), OnOkClick(), Perpetuum.AdminTool.Views, RobotTemplateEditorWindow()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, BuildPath(), CombatDroneAI(), if(), UpdatePrimaryTarget(), while(), SetPrimaryUpdateDelay(), SetLock()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, OnQueueChanged(), if(), lock(), LoadPlayerAndSendReply(), ZoneEnterQueueService(), SendReplyCommand(), while()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, GetTargets(), GangEffect, OnTick(), Perpetuum.Zones.Effects, if(), OnRemoved()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, GetTargetUnits(), foreach(), CollectCoreConsumption(), PBSEffectEmitter, OnPropertyChanged(), Perpetuum.Zones.PBS.EffectNodes, OnApplyEffect()

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, if(), HandleRequest(), GateSetName, Perpetuum.RequestHandlers.Zone, PerpetuumException(), using()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), ListenerHelper(), Perpetuum.Network, AcceptSocketCallback(), catch(), if()

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, if(), DoExtractMinerals(), AcceptVisitor(), OnAction(), Perpetuum.Modules, RemoteControlledDrillerModule()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, Perpetuum.Services.ExtensionService, IExtensionReader, GetEnablerExtensions(), GetCharacterDefaultExtensions(), GetRobotComponentExtensionBonus(), GetExtensions()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Delete(), GetAll(), IMineralNodeRepository, Update(), Perpetuum.Zones.Terrains.Materials.Minerals, Insert()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, Update(), ToString(), Perpetuum.Zones.NpcSystem.Flocks, GetRespawnTime(), GetNextSpawnTime(), OnMemberDead(), ToDictionary()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots(), GetArtifactInfo(), CreateArtifactFromRecord(), if(), GetArtifacts()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), RenewMappings(), RenewMapping(), foreach(), CreatePortMapAsync(), DeletePortMapAsync(), catch()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, HandleRequest(), GangKick(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsHostile(), EnqueueKill(), if(), SetEP(), Npc(), SearchForMissionOwnerAndSubmitKill(), IsWalkable()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, INpcPresences, HasActivePresence(), Perpetuum.Zones.NpcSystem, GetAllActivePresences(), GetActivePresence(), GetNextPresence()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Remove(), Update(), AwardPseudoThreats(), AddOrRefreshExisting(), Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, if(), Get(), CreatePresenceConfigurationFromRecord(), GetAll()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, if(), CreateCorporationHangarStorage(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader, GetAll(), foreach()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseSpawnState(), OnSpawned(), NPCBaseGrowthState(), GrowthState(), GrowSpawnState(), for(), if()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, Log(), CheckTargetConsistency(), if(), SetTargetPosition_ConfigTarget(), ResetMyDictionary(), switch(), PerpetuumException()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Update(), Start(), TimeKeeper(), Reset(), Perpetuum.Timers, SetStart()

### Community 615 - "Entity (Community 615)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, IsItemTrashed(), Get(), return(), Perpetuum.Containers.SystemContainers, Trashcan, MoveToTrash()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, SeasonWizardWindow(), OnFinishOrNextClick(), Perpetuum.AdminTool.Views, if(), Close(), InitializeComponent()

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), LogEventFormatter(), GetHistory(), Format(), Log()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, InitItems(), foreach(), EntitiesModule, Perpetuum.Bootstrapper.Modules, NamedParameter(), Load()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Perpetuum, ToString(), CheckArguments(), foreach(), Command(), if()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Loot, RefreshOriginalFromCurrent(), NpcLootSnapshot

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), GetCommands(), foreach(), CommandsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, Perpetuum.AdminTool.ViewModels, switch(), LoginViewModel(), LoginAsync(), Cancel(), OpenSettings()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Update(), Visit(), if(), ModuleActivator(), TryActiveModule(), Perpetuum.Zones.NpcSystem.AI

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, foreach(), catch(), BuildHttpWebRequest(), BuildMessageBody(), MappingException(), Open.Nat.Upnp, GetXmlDocument()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, Perpetuum.Services.TechTree, TechTreeService(), GetUnlockedNodes(), GetInfo(), AddInfoToDictionary(), NodeUnlocked()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, SetupEffect(), SupportRemoteControllerModule(), Perpetuum.Modules, CreateAndConfigureRcu(), AddProperty(), if()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, HandleRequest(), foreach(), ExtensionRevert, using(), Perpetuum.RequestHandlers.Extensions, if()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, AddLanguageWindow(), InitializeComponent(), if(), OnAddClick()

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, ToDictionary(), ChannelMember(), Perpetuum.Services.Channels, HasRole(), WithRole(), ToString()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, InitModules(), IsRobotAllowed(), return(), ChangeModule(), foreach(), EquipModule(), if()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, Perpetuum.AdminTool.ViewModels, RefreshAsync(), OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), foreach(), CanRefresh(), catch()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, ITcpConnection, Disconnect(), Send(), Perpetuum.Network, Receive(), TcpConnectionEventHandler()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Remove(), AddItem(), AutoMarketTradeListViewModel(), LoadAsync(), catch(), QueueSave(), Perpetuum.AdminTool.ViewModels

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, Perpetuum.RequestHandlers.Corporations, CorporationVoteCast, if(), HandleRequest(), using(), PerpetuumException()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), FlockSnapshot, Perpetuum.AdminTool.Npc, FlockRow()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), foreach(), catch(), DockAll(), Perpetuum.RequestHandlers, HandleRequest()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, Perpetuum.AdminTool.Npc, CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), PresenceSnapshot, PresenceRow()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, GetAll(), Get(), CreateMtProductFromRecord(), MtProductRepository, Perpetuum.Accounting, if()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Initialize(), AddTechTreeRow(), AddResearchCost(), AddEnablerExtension(), var(), LoadFromClone(), Perpetuum.AdminTool.NewItem

### Community 705 - "Entity (Community 705)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, RobotTemplateRelationsView(), while(), Perpetuum.AdminTool.Views, OnReloadClick(), OnAddClick(), InitializeComponent(), OnSaveClick()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAll(), Get(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), Perpetuum.Accounting.Characters, GetAllByAccount()

### Community 659 - "Entity (Community 659)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithPropertyModifier(), WithDuration(), WithOwner(), if(), Build(), foreach(), EffectBuilder()

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers, using(), ItemShopBuy

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, ToString(), Perpetuum, Parse(), ToBytes(), Message()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetHighScores(), GetCharacterHighScores(), Perpetuum.Services.HighScores, IHighScoreService, UpdateHighScore()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.29
Nodes (7): IState.cs, Perpetuum.StateMachines, _onExit(), _onUpdate(), _onEnter(), IState, Create()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, AddTemplateRelationRowWindow(), InitializeComponent(), OnAddClick()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, LoadCwData(), Perpetuum.RequestHandlers.Characters, CharacterWizardData(), CreateCharacterWizardData(), HandleRequest()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), if(), Argument(), Check(), Perpetuum

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Clear(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Contains(), Remove(), IIndustrialValueManager

### Community 993 - "Entity (Community 993)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, HandleRequest(), BaseGetMyItems(), PerpetuumException(), if(), Perpetuum.RequestHandlers

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, using(), Perpetuum.RequestHandlers.Missions, MissionStart(), if(), HandleRequest()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawBlockingByDefinition(), foreach()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, foreach(), Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors, catch(), HandleRequest()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, if(), DockingBaseHelper(), GetAllPublicDockingBases(), CreateUnit(), return(), UnitHelper()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, SetFlag(), return(), Perpetuum.ExportedTypes, EntityAttributeFlags(), HasFlag()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, HandleRequest(), GetMyKillReports, switch(), return()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold, if(), Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, if(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), HandleRequest(), PerpetuumException()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, AddEffect(), IZoneEffectHandler, Perpetuum.Zones.Effects.ZoneEffects, RemoveEffect(), OnEnterZone()

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, InitializeComponent(), if(), AutoMarketView(), Perpetuum.AdminTool.Views, OnFirstLoaded()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), OnReloadClick(), InitializeComponent(), if(), Perpetuum.AdminTool.Views

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, using(), Perpetuum.RequestHandlers.Socials, if(), HandleRequest(), SocialBlockFriend

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, HandleRequest(), using(), ProductionRemoveFacility(), if(), Perpetuum.RequestHandlers.Production

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, ZoneNpcFlockSet(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, Open.Nat.Discovery, AnalyseReceivedResponse(), ISearcher, Receive(), Search()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, OnGathererMaterial(), Perpetuum.Modules, if(), GathererModule(), CalculateEp()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, PerpetuumException(), AccountGet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, if()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, foreach(), if(), ProductionInProgressCorporation()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, HasActivePresence(), GetAllActivePresences(), GetActivePresence(), if()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialDeleteFriend, if()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, LoadFlocks(), DirectPresence(), _flockConfigurationBuilderFactory(), CreateFlockConfigurationBuilder(), for(), Perpetuum.Zones.NpcSystem.Presences

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, Perpetuum.Items, Initialize(), ServerWideEpBooster, AddProperty(), Activate()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, foreach(), AddMany(), AddWithStack(), Perpetuum.Services.Looting, if()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToHomeAI(), Update(), ToAggressorAI(), FillModuleActivators(), Enter(), Perpetuum.Zones.NpcSystem.AI

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector()

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick(), NewEntityWindow(), InitializeComponent()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), BuildStatusMessage(), if(), ExpiringPBSDockingBase(), using(), SendMailStatusAsync()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), while(), VisitLiquidLayer(), CompareTo(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), foreach(), PresenceFlocksViewModel(), Perpetuum.AdminTool.ViewModels, ReloadAsync()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), LoginWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, HandleRequest(), if(), ZoneGetZoneObjectDebugInfo(), PerpetuumException(), Perpetuum.RequestHandlers

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, ToString(), return(), Perpetuum, GetHashCode(), FromDelta(), IsBetween()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, using(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, if(), HandleRequest()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, OnAction(), AcceptVisitor(), ModifyValueByReactorRadiation(), AddProperty(), Perpetuum.Modules, OnError()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, FieldTerminalInfo, HandleRequest()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, Perpetuum.RequestHandlers, if(), ItemShopList(), HandleRequest(), PerpetuumException()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, Perpetuum, using(), for(), action(), if()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, using(), if(), RemoveAmmo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, SetHomeRange(), WithIDGenerator(), Perpetuum.Zones.NpcSystem.Flocks, FromDictionary(), action(), Factory()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, foreach(), Visit(), Repair(), Perpetuum.Items, ItemRepairer

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, AddOrRefreshExisting(), AwardPseudoThreats(), if()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, IProcess, Start(), Perpetuum.Threading.Process, Stop(), Update()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, UpdateChannel(), if(), LeaveChannel(), foreach(), DiscordIntegrationMessage(), ChannelManager()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, Perpetuum.Timers, Add(), foreach(), TimerList, Update()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), HandleRequest(), ZoneItemShopList, if()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, AnonymousDisposable(), Create(), if(), Dispose(), Perpetuum.Threading

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), while(), if(), foreach(), CreateTerrainDataFilename(), for()

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, AddInvite(), IGangInviteService, Perpetuum.Groups.Gangs, RemoveInvite(), GetInvites()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), ITeleportDescriptionRepository, Perpetuum.Zones.Teleporting, Insert(), GetAll()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits(), HandleRequest(), return(), Perpetuum.RequestHandlers, GetDefinitionConfigDict()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName, using(), if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Perpetuum.Robots.Fitting, Get(), GetAll(), Insert(), CharacterFittingPresetRepository()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, if(), EconomyInsuranceView(), Perpetuum.AdminTool.Views, OnLoaded(), InitializeComponent()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, GatewayAddresses(), DnsAddresses(), IIPAddressesProvider, UnicastAddresses(), Open.Nat.Utils

### Community 866 - "Entity (Community 866)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, catch(), OnPropertyChanged(), NewSeason(), NavigateToSeason(), ShowPackagesPanel(), LoadAsync()

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, OnCancelClick(), Perpetuum.AdminTool.Views, ConfirmSqlWindow(), OnConfirmClick(), InitializeComponent()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, Perpetuum.Zones.Terrains.Terraforming.Operations, if(), LevelTerraformingOperation(), ProduceDirection(), AcceptVisitor()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, CollectEnvironmentFromPosition(), IEnvironmentHandler, ListEnvironmentDescriptions(), Perpetuum.Zones.Environments, SampleEnvironment()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), PopulateModulePicks(), RobotTemplateSlotViewModel(), while(), Perpetuum.AdminTool.ViewModels, OnModuleDefinitionChanged()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, Exception(), Discover(), catch(), if(), UpnpSearcher(), foreach()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, CharactersRegisterHelper(), ReloadRegistration(), GetRegisteredCharacters(), GetMaxRegisteredCount(), Perpetuum.Zones.PBS

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, Perpetuum.Zones.Effects, InvulnerableEffect, if(), OnTick(), OnRemoved()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, LargeHarvesterModule(), CreateBeam(), DoHarvesting(), if(), catch(), Perpetuum.Modules

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Update(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Delete(), Insert()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Create(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationSetMembersNeutral(), foreach(), HandleRequest()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Average(), DivideTicks(), Perpetuum, Max(), Min(), Divide()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, Load(), Save(), if(), AppSettingsStore, Perpetuum.AdminTool.Settings

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), PBSSetStandingLimit, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), AcceptVisitor(), if(), ToDictionary()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), IsAdmin(), Perpetuum.Services.Channels.ChatCommands, commandMethod(), IsAdminCommand(), CommandDelegate()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), SetAlive(), if(), incrementLifeSpan(), PopRelic(), SetLoots()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, CreatePath(), Perpetuum.IO, MoveLayerFile(), ReadLayerAsByteArray(), CreateLayerPath()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, AcceptVisitor(), UpdatePlayerVisibility(), Perpetuum.Zones.ProximityProbes, OnUnitsFound(), ProximityProbe, GetNoticedUnits()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, Factory(), Perpetuum.Zones, EnqueueMiningLog(), while(), Update()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest(), ExtensionBuyEpBoost(), if()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), InsertAveragePrice(), GetAveragePriceByMarket(), IsVisible(), GetBaseEid(), Perpetuum.Services.MarketEngine

### Community 966 - "Entity (Community 966)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), if(), Log(), CreateMemberInZone(), NormalFlock(), RespawnAllDeadNpcs()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), VisitTeleport(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), Perpetuum.Zones.Teleporting

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, SelectAndStartConfigMission(), GetFinishedAndLastMissions(), if(), PerpetuumException(), SelectAndStartRandomMission(), TriggeredMissionStart()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Commit(), InDoubt(), Perpetuum.Data, _onCommit(), Prepare(), Rollback()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, ChangeQueue, Clear(), Add(), AddNewEntityName()

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, AddGenerator(), foreach(), CompositeArtifactGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, foreach(), catch(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetInfo

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, OnCancelClick(), OnAddClick(), InitializeComponent(), AddKeyWindow(), Perpetuum.AdminTool.Views

### Community 982 - "Entity (Community 982)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveResearchCost(), RemoveEnablerExtension(), if(), RemoveTechTreeRow(), foreach(), HasDuplicatePointTypes()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, foreach(), if(), ToCharacter(), Perpetuum.Accounting.Characters, GetCharacterIDs()

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, EventListenerService(), if(), catch(), NotifyListeners(), PublishMessage(), lock()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, ContainsKey(), TryGetValue(), CopyTo(), Clear(), Contains()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetPrices(), GetGroupInfos(), TechTreeInfoService, GetNodes(), Perpetuum.Services.TechTree

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, Perpetuum.RequestHandlers, BaseListFacilities(), if(), HandleRequest(), switch()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRename(), if()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountDelete(), if(), PerpetuumException()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder(), Create()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), DebugInfo(), Perpetuum.Log, Logger(), Error(), Exception()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, Perpetuum.Common, foreach(), if(), LoadSettingsFromFile(), SettingsLoader()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, PerpetuumException(), ZoneDecorSet, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, IsMatchingWithItem(), RandomResearchKit(), GetCalibrationDefaults(), if()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, TryGetRobotFromZone(), using(), switch(), Perpetuum.RequestHandlers, foreach(), HandleRequest()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged(), OnActivityTypeChanged(), InitializeMaterialLists(), Perpetuum.AdminTool.Seasons, OnTargetDefinitionIdChanged()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, OnFilterChanged(), Perpetuum.AdminTool.ViewModels, if(), CategoryFlagsPickerViewModel(), MatchesFilter()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, if(), Perpetuum.Services.MissionEngine.MissionStructures, Kiosk(), AcceptVisitor(), GetKioskInfo()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Perpetuum.Services.MarketEngine, ProfitingOwnerSelector, GetProfitingOwner(), Visit(), if()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, return(), Position(), EntityDefaultOptions(), Perpetuum.EntityFramework, ToGenxyString()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), foreach(), PlaceOneType(), SendDrawFunctionFinished()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): Trade.cs, SetOffer(), TransferItems(), Factory(), Perpetuum.Services.Trading, SendFinishCommand(), GetItems()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): Module.cs, if(), Module(), OnUpdateProperty(), foreach(), ApplyRobotPropertyModifiers(), AddProperty()

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, Perpetuum.Services.Relics.Relics, if(), PopRelic(), SetAlive(), ArenaRelic

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, foreach(), Generate(), CompositeLootGenerator(), GetInfos(), Perpetuum.Services.Looting

### Community 856 - "Entity (Community 856)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, return(), if(), DisplaySlopesFromBuffer(), ExecuteTerraforming(), FillBufferWithCurrentAltitude(), CalculateBufferOffset()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), IndustrialPrimaryLockSelectionStrategySelector(), IndustrialPrimaryLockSelectionStrategyBuilder(), WithStrategy()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), using(), ProximityProbeRegisterSet(), Perpetuum.RequestHandlers, HandleRequest()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceBuy()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, RobotTemplateDelete(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, using(), MissionReset(), Perpetuum.RequestHandlers.Missions, HandleRequest(), if()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, SaveAs(), Perpetuum.AdminTool.Export, if(), ExportScriptViewModel(), CopyToClipboard()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), Perpetuum.RequestHandlers.Markets, MarketFlush(), foreach(), HandleRequest()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, if(), foreach(), CorporationDocumentOpen, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationDropRoles, if(), HandleRequest()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, OnAction(), if(), foreach(), NeuralyzerModule(), Perpetuum.Modules

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetAllByDockingBase(), Perpetuum.Services.Sparks.Teleports, GetCommon(), GetAllByCharacter()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, RebuildPickItems(), OnPropertyChanged(), if(), RefreshFilter(), catch(), foreach()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Delete(), DefaultZoneUnitRepository(), Perpetuum.Zones.ZoneEntityRepositories, Update(), Insert()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, foreach(), CorporationDocument(), CorporationDocumentConfig(), DeleteAllRegistered(), ToDictionary(), if()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, PerpetuumException(), ItemShop(), if(), UpdateGlobalPurchaseCount(), CheckStanding(), GetAll()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), ToAttackCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, ExecuteHelper(), DbQuery(), foreach(), if(), SetParameter(), Execute()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Factory(), Perpetuum.Zones, HarvestLogEntry, while(), Update(), EnqueueHarvestLog()

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), Perpetuum.Services.MissionEngine.Missions, if(), MissionResolveInfo, FromRecord()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, Perpetuum.Services.HighScores, UpdateHighScore(), GetCharacterHighScores(), HighScoreService, GetHighScores(), where()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, if(), ConsumeAmmo(), CoreBoosterModule(), OnAction()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCreateClick(), OnCancelClick(), NewTemplateWindow(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, SeasonDetailView(), while(), OnBackClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): LandMine.cs, if(), CheckDeploymentAndThrow(), GetThis(), UpdateVisibility(), OnDead(), IsDetected()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, if(), SpreadAggro(), CleanupAllAttackers(), foreach(), NpcReinforcementSpawner(), UpdateAggro()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, Perpetuum.RequestHandlers.FittingPreset, FittingPresetDelete, HandleRequest(), using(), SendAllPresetsToCharacter()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, using(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Init(), GetSetIdsForDefinition(), IEquipmentSetRepository, GetThresholds(), Perpetuum.Robots.EquipmentSets

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, SetSparkState(), if(), SparkHelper(), CreateUnlockedSparkFromRecord(), UnlockSpark(), CreateSparksListMessage()

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, OnApplyingEffect(), AcceptVisitor(), AddProperty(), CanApplyEffect()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, if(), PBSSetTerritoryVisibility, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, HandleRequest(), AccountConfirmEmail(), PerpetuumException(), if(), Perpetuum.RequestHandlers

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, AccountBan(), if(), PerpetuumException(), HandleRequest()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, Perpetuum.RequestHandlers.Standings, using(), HandleRequest(), foreach(), ForceFactionStandings()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactLoots(), GetArtifacts(), GetArtifactInfo(), Perpetuum.Zones.Artifacts.Repositories, IArtifactReader

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, foreach(), using(), Perpetuum.RequestHandlers.Missions, HandleRequest(), MissionFlush()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), foreach(), if(), DefaultZoneUnitReader()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarSetAccess

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), Perpetuum.RequestHandlers.Zone, if(), ZoneCleanBlockingByDefinition(), HandleRequest()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, PerpetuumException(), Perpetuum.RequestHandlers.Zone, ZoneDrawBlockingByEid(), if(), HandleRequest()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, BuildCommand(), PerpetuumException(), if(), Log()

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, Perpetuum.Services.Relay, ToDictionary(), for(), GoodiePack, if()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler(), HandleRequest(), SendRobotTemplateListWhenTransactionCompleted(), SendRobotTemplateList(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, TerrainLock(), Perpetuum.Zones.Locking.Locks, if(), AcceptVisitor(), Equals()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, PerpetuumException(), if(), Perpetuum.RequestHandlers.Corporations, CorporationSearch, HandleRequest()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, Perpetuum.AdminTool.Translations, if(), OnPropertyChanged(), HasValue(), TranslationRow

### Community 833 - "Entity (Community 833)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, for(), Factory(), ToDictionary(), WriteToSql(), Perpetuum.Services.ProductionEngine, Init()

### Community 834 - "Entity (Community 834)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, if(), Perpetuum.RequestHandlers.Zone, ProximityProbeRemove, using(), HandleRequest()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, using(), if(), PBSRenameNode, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 831 - "Entity (Community 831)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, using(), HandleRequest(), AddSafeSpawnPoint(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcAddSafeSpawnPoint

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), GetUnlockedNodes(), AddInfoToDictionary(), CachedTechTreeService(), Perpetuum.Services.TechTree

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, GetAllByCharacter(), InsertToDb(), Converter, Convert(), DeleteFromDb()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, CorporationHangarPayRent, using(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, ActiveEnergyState(), PBSArmorRepairerNode(), foreach(), if(), EnergyStateFactory(), WarmUpEnergyState()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, ZoneForceDeconstruct, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayerOrThrow(), Perpetuum.Zones, GetPlayer(), SendMessageToPlayers(), ToPlayerOrGetOwnerPlayer(), GetCharacters()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, Factory, Perpetuum, RegisterCreator(), TryCreate(), if()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, DoBeams(), if(), CheckReinforcements(), OnSpawning(), ExpireWave(), DoSpawning()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), CreateFromRecord(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateSapAttackersSpawn(), SapAttackersRepository

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnUpdate(), OnSpawned(), OnPresenceExpired(), foreach(), if()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, Perpetuum.Zones.NpcSystem, NpcBossInfoBuilder(), CreateBossInfoFromDB(), if(), GetBossInfoByFlockID()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LineOfSight(), GetAltitude(), for(), Perpetuum.Zones, LOSResult, CylinderIntersection()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, Perpetuum.RequestHandlers.Production, if(), HandleRequest(), using(), ProductionLineSetRounds()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, ModifyCycleTime(), AcceptVisitor(), if(), IntrusionScannerAmmo(), Perpetuum.Zones.Scanning.Ammos

### Community 991 - "Entity (Community 991)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), OnTick(), Perpetuum.Zones.Effects, SetCorePerTick(), CoTEffect

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, IntIDGenerator(), CreateLongIDGenerator(), Perpetuum.IDGenerators, CreateIntIDGenerator(), LongIDGenerator()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, Perpetuum.RequestHandlers.Channels, foreach(), HandleRequest(), if(), ChannelCreateForTerminals()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), PBSSetReimburseInfo, using()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, PerpetuumException(), WriteSuccessLog(), MissionTargetInProgress(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget(), if()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, catch(), CharacterCheckNick(), Perpetuum.RequestHandlers.Characters, if(), HandleRequest()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, PerpetuumException(), NotImplementedException(), if(), foreach(), GangRepository(), InsertMember()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, Perpetuum.Accounting, IAccountRepository, GetAccessLevel(), GetBySteamId(), Get()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, GetInvite(), if(), foreach(), RemoveInvitesByGang(), Perpetuum.Groups.Gangs

### Community 989 - "Entity (Community 989)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, foreach(), DistanceConstants, Perpetuum.Zones, if(), GetEnumDictionary()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, if(), EnumIntConverter, Perpetuum.AdminTool.Common, Convert(), ConvertBack()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, ModifyValueByReactorRadiation(), AddProperty(), OnAction(), OnError(), AcceptVisitor(), Perpetuum.Modules

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TakeTransportAssignment(), using()

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, if(), SetupEffect(), ArmorHardenerModule, AcceptVisitor()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, CheckPlayersInRange(), CheckInactivePlayers(), PassiveHackingSAP(), if(), foreach(), UpdatePlayerScores()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, ITechTreeService, Perpetuum.Services.TechTree, NodeUnlocked(), AddInfoToDictionary(), GetUnlockedNodes()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), GetCurrentDayTime(), OnSubscribe(), Perpetuum.Services.Daytime, Subscribe(), Update()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRepair, Perpetuum.Services.ProductionEngine, OutpostMill, OutpostPrototyper, OutpostResearchLab, OutpostRefinery

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, Perpetuum.RequestHandlers, SignInSteam(), PerpetuumException(), LoadAccount(), if()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, SendSafeSpawnPoints(), NpcDeleteSafeSpawnPoint

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AcceptVisitor(), Perpetuum.Modules, ArmorRepairerBaseModule(), ArmorRepairModule(), UpdateProperty(), AddProperty()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, BuildCommand(), values(), Perpetuum.Groups.Corporations, CorporationTransactionLogger, if()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetSourceZone(), SetSourceTeleport(), SetTargetTeleport(), SetType(), SetTargetZone()

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Get(), Perpetuum.Zones, GetNameByZoneId(), ZoneStorage

### Community 950 - "Entity (Community 950)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToAggressorAI(), UpdateHostile(), ToRetreatCombatDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Exit()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Heuristic(), _calculator(), Calculate(), Perpetuum.PathFinders, HeuristicCalculator()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), CanApplyEffect(), AcceptVisitor(), OnError(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAllByPresence(), FlockConfigurationRepository(), GetAll(), cast(), Delete()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), HandleRequest(), NpcPlaceSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, PerpetuumException(), foreach(), if(), Perpetuum.Items, ItemPacker, Pack()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, values(), ZoneArtifactRepository(), Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact(), InsertArtifact()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), OnCancelClick(), AddNpcLootRowWindow(), InitializeComponent()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, GenerateLoot(), if(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, GetFlockLootInfos(), ILootService, GetIntrusionLootInfos(), GetNpcLootInfos()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), Perpetuum.Groups.Gangs, foreach(), OnGangDisbanded(), RemoveInvite(), Stop()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, catch(), ZoneDrawDecorEnvByDef, foreach(), HandleRequest()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, LoadAsync(), Perpetuum.AdminTool.ViewModels, SeasonStatisticsViewModel(), foreach(), Refresh()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), OnPropertyChanged(), if(), foreach(), ScoringModeOption(), ValidateStep1()

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, Perpetuum.RequestHandlers.Characters, foreach(), HandleRequest(), CharacterGetProfiles(), if()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Perpetuum.Groups.Gangs, GangInviteInfo(), if(), ForceRemove(), Update()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, foreach(), if(), CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns(), CleanEnvironmentWithMirrorAndTurns(), using()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, Perpetuum.Services.Trading, GetTrade(), ITradeService, ClearTrade(), AddTrade()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), SendSafeSpawnPoints(), NpcSetSafeSpawnPoint

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Characters, CharacterDelete()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, FittingPresetSave(), using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, GangInvite(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, if()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, Perpetuum.AdminTool.Views, OnOkClick(), OnCancelClick(), AttributeFlagsPickerWindow(), InitializeComponent()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), Perpetuum.Zones.PBS.Reactors, FeedWithItems(), CoreFromEnergyWell(), PBSActiveObjectAction(), ToDictionary()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, InsuranceBuy(), if(), GetInsurancePrice(), foreach(), InsuraceFacility(), return()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Perpetuum.Items, LoadPrices(), GetDefaultPrice(), GetAveragePrice(), Factory(), GetAverageWorldPriceByComponents()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, HandleRequest(), AccountUnban(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), if()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, for(), HandleRequest(), if(), Perpetuum.RequestHandlers.Zone

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsPassable(), DamageToPlantOnArea(), ClearPlantBlocking(), IsBlocked(), for(), if()

### Community 900 - "Entity (Community 900)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onCompleted(), Perpetuum.Reactive, AnonymousObserver(), _onNext(), _onError()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, using(), ProductionLineStart(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using(), MissionDeliver()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, await(), Perpetuum.AdminTool.Views, OnFirstLoaded(), EconomyNicFlowView(), InitializeComponent()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnItemCountChanged(), OnNameChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnPropertyChanged()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnDamageTaken(), IncrementNpcScore(), IncrementPlayerScore(), OnTakeOver(), Perpetuum.Zones.Intrusion, foreach()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Clear(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, IThreatManager, Contains()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), Perpetuum.RequestHandlers.Zone, HandleRequest(), PerpetuumException(), KioskInfo

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Activate(), if(), Perpetuum.Items, PerpetuumException(), RespecToken

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, CheckAccuracy(), GetDamageBuilder(), FirearmWeaponModule(), AddProperty(), Perpetuum.Modules.Weapons

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, RiftSpawnPositionFinder(), while(), Update(), OnRiftRemovedFromZone(), if()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, OfNullableLong(), Of(), Identifier(), OfNullableInt(), Perpetuum.AdminTool.Editing

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, UpdateAllProperties(), CreateEffect(), GetProperties(), ShieldHardenerModule(), Perpetuum.Modules.EffectModules

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnReloadClick(), OnCloseClick(), Perpetuum.AdminTool.Views, PresenceFlocksWindow(), InitializeComponent()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDeconstruct(), ComputeAmountOnDead(), ComputeAmountOnDeconstruct(), GetConstructionAmmoLootOnDead(), GetByTargetDefinition()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, catch(), if(), HostStateService, OnStateChanged(), Perpetuum.Host

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Corporations, CorporationInviteReply()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithSourcePosition(), WithTargetPosition(), WithDuration(), if(), BeamBuilder(), WithPosition()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, PerpetuumException(), if(), IntrusionSAPGetItemInfo, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, AddPresence(), IPresenceManager, CreatePresence(), Perpetuum.Zones.NpcSystem.Presences, GetPresences()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, foreach(), GetWorldTargets(), TeleportWorldTargetHelper(), Perpetuum.Zones.Teleporting, if()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, ReadMissionInProgressByRecord(), for(), FindMyStructure(), foreach(), if(), switch()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Visit(), Perpetuum.Zones.NpcSystem.AI, BodyPullThreatHelper(), if(), ProcessNpcThreats()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, SelectMany(), if(), foreach(), ToDictionary(), Perpetuum.Zones.Teleporting

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, IsActivePresence(), DeactivatePresence(), INpcPresence, SetActivePresence()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, fixed(), while(), Update(), Perpetuum.Threading, if()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, HandleRequest(), AccountOpenCreate(), if(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Perpetuum.Zones.Terrains.Terraforming, AcceptVisitor(), TerrainDegradeOperation(), Prepare(), DoTerraform()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, foreach(), using(), TechTreeResearch, HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, ForceDockAdmin(), ForceDock, HandleRequest(), using()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckContainerType(), CheckCombatState(), CheckActiveModules()

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, SelectRandomFlockByPresence(), foreach(), Perpetuum.Zones.NpcSystem.Presences, RandomFlockSelector(), if()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, CalculateCorePerTick(), SetupEffect(), Perpetuum.Modules.EffectModules, AddProperty(), StealthModule()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, CreateZoneEffectFromRecord(), catch(), Perpetuum.Zones.Effects.ZoneEffects, GetStaticZoneEffects()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, if(), GlobalTimer(), Perpetuum.Timers, IsPassed()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, Perpetuum.Bootstrapper.Modules, if(), Load()

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), Perpetuum.Items, DefaultPropertyModifierReader, GetByDefinition()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGForge()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, HandleRequest(), using(), MailOpen, Perpetuum.RequestHandlers.Mails

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), foreach(), ZoneMakeGotoXY(), Perpetuum.RequestHandlers.Zone

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, ItemCountOnZone(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Exit(), Update(), ReturnToHomePosition(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if(), DiscordIntegrationHandler()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, foreach(), PriceCalculator(), ItemPriceHelper(), Visit(), if()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, if(), Delete(), Update(), Perpetuum.Robots.Fitting, Insert()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, if(), GetRifts, HandleRequest()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, using(), ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone, if(), HandleRequest()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, HandleRequest(), ZoneSOS(), Perpetuum.RequestHandlers, if()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyAreaToByteArray(), IUpdateableLayer, Perpetuum.Zones.Terrains, CopyFromStreamToArea()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, HandleRequest(), GenerateTerritoryDictionary(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories, foreach()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.33
Nodes (6): Behavior.cs, AggressiveBehavior(), Create(), Perpetuum.Zones.NpcSystem.AI.Behaviors, switch(), RemoteControlledTurretBehavior()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneRemoveByDefinition

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, if(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, CharacterCreditService, SetCredit(), Perpetuum.Accounting.Characters, GetCredit()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), ProductionHistory, if(), Perpetuum.RequestHandlers.Production

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, ProductionLineCalibrate(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), Clear(), DateTimeOffset(), foreach(), Perpetuum

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCreate()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, SentryTurretIdleAI(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, if()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, CanDeploy(), if(), AreaBombDeployer()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentCreate

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, HandleRequest(), if(), Perpetuum.RequestHandlers, EnableSelfTeleport()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if(), PBSFeedableInfo

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, CorporationVoteStart, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAbort(), HandleRequest()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, SetKeepAlive(), catch(), Perpetuum.Network, fixed()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, UpdateNews

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTargetProduction(), Visit_MissionTarget(), Visit_MissionStructureTarget(), Visit_MissionTargetRunsOnZone(), Visit_RandomMissionTarget()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, CheckResult(), FindClosestWalkable(), GetRandomPos(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Perpetuum.Zones.Gates, CheckBlockingAndThrow(), GateDeployer(), Deploy()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, CompositeLogger(), Log(), Perpetuum.Log.Loggers, foreach()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, Init(), RandomFlockReader, GetByPresence()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, ApplyMiningAmountModifier(), AddProperty(), Perpetuum.Modules, TryGetMiningAmmoModifier(), CalculateValue()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Mails, MailUsedFolders

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRename()

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, Perpetuum.RequestHandlers.Mails, using(), HandleRequest(), MassMailDelete

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, PrintDebug(), if(), GetLootItems(), IsInAssignment(), foreach()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelLeave(), if()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, using(), SignOut, Perpetuum.RequestHandlers, HandleRequest()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, EjectCargo(), Kill(), IsHostile(), if(), IndustrialTurret()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, Update(), if(), PBSObjectSaver(), Perpetuum.Zones.PBS

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), AddNews, Perpetuum.RequestHandlers, HandleRequest()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, if(), foreach(), catch(), TryAdd(), OnPropertyChanged()

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, Perpetuum.Zones.Teleporting, foreach(), StrongholdTeleportTargetHelper(), GetStrongholdTargets()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, if(), GetWebResponse(), using(), SoapClient(), InvokeAsync()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Shutdown(), if(), Perpetuum.AdminTool, OnStartup()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, RequestHandlerProfiler(), HandleRequest(), Perpetuum.Host.Requests

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, MailDelete, HandleRequest(), Perpetuum.RequestHandlers.Mails, using()

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, MineralScanResultCreateItem, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToGatheringIndustrialDroneAI()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, WeatherMonitor(), WeatherEventListener(), _onNext(), Perpetuum.Services.Weather

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), Perpetuum.RequestHandlers, Ping, HandleRequest()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, foreach(), CharacterList(), HandleRequest()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), OnInsertToDb(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, CheckTargetForForgeAndThrowIfFailed(), GetDynamicTemplateDefinition()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, ChangeState(), FiniteStateMachine, Update(), Perpetuum.StateMachines

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), if(), OnMineralScanned()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, HandleRequest(), using(), MissionStartFromZone(), Perpetuum.RequestHandlers.Zone

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), UseItemVisitor(), if(), Perpetuum.RequestHandlers.Zone

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, switch(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, FittingPresetList, HandleRequest()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Stop(), Perpetuum.Threading.Process, if(), catch(), Start()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, using(), HandleRequest(), CorporationDocumentTransfer, Perpetuum.RequestHandlers.Corporations

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, HandleRequest(), CorporationDeleteMyApplication, Perpetuum.RequestHandlers.Corporations, if()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), EquipAmmo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, HandleRequest(), using(), ProductionRepair(), Perpetuum.RequestHandlers.Production

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, Perpetuum.RequestHandlers, using(), RobotEmpty, HandleRequest()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, AlarmSwitch(), foreach(), if(), OnPeriodOver(), RegisteredPlayer()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, Perpetuum.RequestHandlers.Production, ProductionResearch(), using(), HandleRequest()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDeleteApplication

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, foreach(), IntrusionEnabler()

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, HandleRequest(), TransportAssignmentRetrieve, Perpetuum.RequestHandlers.TransportAssignments, using()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSiteSetEffectBonus, using()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, GetAllRewards(), TrainingRewardRepository(), TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteChar(), GenxyWriter(), if(), WriteHexInteger(), for()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, SparkExtensionsReader, Perpetuum.Services.Sparks, foreach(), GetAllBySparkID()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, BaseGetInfo(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, MineralLayerVisitor, LayerVisitor, VisitLiquidLayer(), VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, while(), Build(), Generate(), IsPassable()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, HandleRequest(), PBSSetConnectionWeight, using(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, INotifyLayerUpdated, LayerUpdated(), Perpetuum.Zones.Terrains, LayerAreaUpdated()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, Perpetuum.Items, TryGetPropertyModifier(), IPropertyModifierCollection, GetPropertyModifier()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, TrainingKillSwitch, UseItem(), if(), Perpetuum.Zones.Training

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), TurretAI(), Update(), ToActiveAI()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, GetExtensionHistory(), ExtensionHistory(), HandleRequest()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Activate(), CalibrationCapsuleRecord(), Perpetuum.Items, CalibrationProgramCapsule()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, for(), LoadCloneExtendedAsync(), Perpetuum.AdminTool.NewItem, LoadAsync(), IN()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, CharacterIsOnline(), if(), HandleRequest()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterNickHistory, foreach()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), CorporationGetDelegates, if(), Perpetuum.RequestHandlers.Corporations

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, HandleRequest(), foreach(), CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, Perpetuum.RequestHandlers.Production, ProductionRefine(), using(), HandleRequest()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, using(), ZoneSampleEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, using(), TransportAssignmentGiveUp, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, Load(), CachedRobotTemplateReader()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, Perpetuum.RequestHandlers, HandleRequest(), SetRobotTint, using()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, CreateTargetItem(), CheckGlobalLimit(), ToDictionary(), Perpetuum.Services.ItemShop, RemoveFromContainer()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, if(), GetNames(), for(), ToEnumerable(), return()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), ToEnumerable(), Perpetuum.Data, return()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), Perpetuum.Reactive, Dispose(), Observer, OnError()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, return(), TryGetValidPosition(), Perpetuum.Services.EventServices.EventProcessors, ValidateMessage(), HandleMessage()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, GetById(), CustomRiftConfigReader(), Destination(), CustomRiftConfig(), if()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), Perpetuum.RequestHandlers.Markets, MarketInsertStats, HandleRequest()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, CharacterTransactionLogger, Perpetuum.Accounting.Characters, if(), BuildCommand()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, NullMovement, Update(), Perpetuum.Zones.Movements, Start()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), With(), WithDefinition(), SetID(), Build()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Update(), Enter(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), ToString(), Perpetuum.Services.Social, ToDictionary()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultCorporations(), GetStanding(), GetStandingForDefaultAlliances(), Perpetuum.Services.Standing, SendStandingToDefaultAlliances()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvironment, using()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Factory(), HandleCorporationCommand(), switch(), GetOrAddCorporation(), Perpetuum.Groups.Corporations

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, EnergyStateFactory(), ActiveEnergyState(), if(), WarmUpenergyState(), PBSFacilityUpgradeNode()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, PerpetuumException(), SparkTeleportRepository(), CreateFromRecord(), if(), NotImplementedException()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, OnUpdate(), LazyInitCycleTime(), Perpetuum.Zones.PBS, PBSActiveObjectAction(), PBSActiveObject()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, ItemPropertyModifier(), Create(), Modify(), if(), switch()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, toDictionary(), if(), Perpetuum.Services.Mail

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, Convert(), LongToForegroundConverter, Perpetuum.AdminTool.Common, ConvertBack()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Perpetuum.Services.Channels.ChatCommands, Create()

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionUnrepairItem

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, RemoteControlledUnit, Initialize(), AddProperty()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), if()

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), if(), Perpetuum.Zones.Terrains, for()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, NullLootGenerator, Generate(), Perpetuum.Services.Looting, GetInfos()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, HandleRequest(), IsGroundTypeFilled(), ZoneFillGroundTypeRandom, Perpetuum.RequestHandlers.Zone, PickRandom()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ItemInfo(), MaterialInfo, ToItem(), Perpetuum.Zones.Terrains.Materials

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, ToDictionary(), if(), Perpetuum.Services.Sparks, UnlockedSpark()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, AddToDictionary(), Init(), OnSave(), OnConnectionCreated(), Perpetuum.Zones.PBS.ProductionNodes

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), HandleRequest(), if(), Perpetuum.RequestHandlers.Missions

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnAction(), Perpetuum.Modules, OnError(), AddProperty(), AcceptVisitor()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadMembersAsync(), Perpetuum.AdminTool.EquipmentSets, LoadThresholdsAsync(), LoadAllSetsAsync(), LoadAggregateFieldsAsync()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, Perpetuum.Zones.Terrains.Materials, MaterialHelper(), LoadMaterials(), GetMaterialInfo()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, Get(), GetAll(), Perpetuum.Robots.Fitting, CorporationFittingPresetRepository()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, EffectPacketBuilder(), Build(), Perpetuum.Zones.Effects, if()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, DecorHandler(), return(), if(), SetDecor(), catch()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, UpdateBlob(), Perpetuum.Zones.Blobs, ApplyBlobPenalty(), IBlobHandler

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeStart()

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, SelectActiveRobot(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList(), HandleRequest(), RobotTemplateList()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, GetHashCode(), ToDictionary(), ToString(), Perpetuum.Items, randomQuantity()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, MassMailOpen, HandleRequest(), using()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, Perpetuum.RequestHandlers.TechTree, HandleRequest(), if(), TechTreeGetLogs

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSNodeInfo

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete(), using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), OnRequipUnit(), lock(), ProcessDamage(), DamageProcessor()

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateConfigMissionOptions(), GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, ItemUnpacker, Visit(), Perpetuum.Items, Unpack()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, RobotSetup(), foreach(), if()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnAmountChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateSellOrdersChanged(), OnCreateBuybackOrdersChanged()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, InsertArtifact(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, Update(), RefreshThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, PseudoThreat()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MailMoveToFolder

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), Perpetuum.RequestHandlers, GetAggregateFields(), HandleRequest()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), ExtensionReset, HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, IArtifactRepository, DeleteArtifact()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), IsAllNotIdle(), RunTask()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, AddWeight(), if(), GetHashCode(), PBSConnection(), WriteLog()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility, using()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), PerpetuumException(), GenxyException(), switch(), CanUse()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Perpetuum.Units, Build(), UnitPropertiesUpdatePacketBuilder(), foreach()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, while(), LoadAllAsync(), Perpetuum.AdminTool.Loot, NpcLootRepository()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckContainerType(), CheckCombatState(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), CheckFieldTerminalRange()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems, Perpetuum.RequestHandlers

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, using(), Dock, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, IContainerAccessChecker, Create(), CheckDockedState(), switch(), Perpetuum.Containers

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, AutoMarketStatisticsViewModel(), CanRefresh(), Perpetuum.AdminTool.ViewModels, RefreshAsync(), Translate()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, TransportAssignmentCancel, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, BaseSelect, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationVoteSetTopic

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetEffect, HandleRequest()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, Perpetuum.RequestHandlers.Zone, ZoneDecorLock, using(), HandleRequest()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneClearWalls

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), StopProcess(), foreach(), if(), ProcessManager()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, WriteLog(), ContainerLogger(), AddLogEntry(), if(), foreach()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToDictionary(), ToString(), Perpetuum.Zones.Intrusion, StabilityBonusThreshold()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, GetLootItemBuilder(), IArtifactLoot, Perpetuum.Zones.Artifacts, ArtifactLoot()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, GetTagger(), ITaggable, Tag(), Perpetuum.Units

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PvpRiftSpawnPositionFinder(), FindSpawnPosition(), PveRiftSpawnPositionFinder(), SpawnRift(), RiftManager()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GenerateDeliveryHelpers(), DeliverMissionByRequest(), PerpetuumException(), DeliverSingleMission()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, WriteLogToDb(), AdminCommandRouter(), if(), ParseAdminCommand(), TryInvokeCommand()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, using(), ZoneSampleDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, if(), HandleRequest(), GetNews, Perpetuum.RequestHandlers

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp(), Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionCategoryList(), LoadExtensionCategories()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, PopulatePicks(), RebuildSlots(), LoadFromGenxy(), foreach(), if()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest(), IntrusionSAPSubmitItem

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, AddPresence(), foreach(), if(), PresenceManager(), CreatePresence()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, HandleRequest(), ZoneDisplayMissionRandomPoints(), foreach(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, Perpetuum.RequestHandlers, RedeemableItemActivate(), HandleRequest(), using()

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateBuild()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationHangarLogSet

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), FindContainerOrThrow(), Perpetuum.Zones, ZoneExtensions, foreach()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), AffectOutpostStability(), if()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, HandleOffensivePVPCheck(), BuildScanResultPacket(), Perpetuum.Zones.Scanning.Modules, ScanItems(), ItemScannerModule()

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, CalculateGridSize(), Perpetuum.Collections.Spatial, Size(), Grid

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, MassMail, ToSimpleDictionary(), Perpetuum.Services.Mail, ToDetailedDictionary()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, SetCredit(), Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Missions, MissionAdminListAll()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, SendReimburseInfo(), Perpetuum.RequestHandlers, if(), HandleRequest()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), GetMarketState(), HandleRequest()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, ConvertBack(), InverseBoolConverter, Perpetuum.AdminTool.Common, Convert()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, builder(), AnonymousBuilder(), Build(), Perpetuum.Builders

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), catch(), LogExceptions(), Perpetuum

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, AddProperty(), SetupEffect(), DetectionModule(), Perpetuum.Modules.EffectModules

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Perpetuum.Zones.Artifacts, ToString(), ToDictionary(), Artifact()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest(), GetIntrusionSiteInfo

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, PBSSetReinforceOffset, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, using()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, Perpetuum.RequestHandlers, while(), foreach(), using(), HandleRequest()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, NpcEgg, Initialize(), Perpetuum.Zones.NpcSystem, OnSummonSuccess()

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, AppendTopScoresToPacket(), OnDead(), if(), GetWinnerCorporationEid(), DestructionSAP()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, using(), UpdateControlInfoWithinRange(), if(), for(), ProcessCircleHardEdge()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), Perpetuum.RequestHandlers.Zone, ZoneItemShopBuy, HandleRequest()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), IPresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, Get()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition(), IRoamingPathFinder, FindNextRoamingPosition()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, InitMedicine(), WallHealerDeployer(), if(), DecreaseMedicineAmount(), return()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), ForceConfirmEmail(), Account, Perpetuum.Accounting

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockLoad, FlockSummary, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), LoadAllAsync()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToString(), Perpetuum.Groups.Corporations, ToDictionary()

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), VolunteerCEOProcessor(), Perpetuum.Groups.Corporations, Update()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, DoTeleport(), ITeleportStrategy, ITeleportStrategyFactories

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Ground(), Perpetuum, Point(), GetRandomPosition(), GetCenter()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, foreach(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, ValidateMissionObjectLocations(), if()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, InitializeComponent(), OnCloseClick(), Perpetuum.AdminTool.Views, ExportScriptWindow()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetAvatar, if()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, if(), HandleRequest(), CharacterSettingsGet, Perpetuum.RequestHandlers.Characters

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, using(), HandleRequest(), ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Perpetuum.Services.ExtensionService, Update()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Get(), Remove(), Perpetuum.Services.ExtensionService, ICharacterExtensions

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, if(), AccountCreate()

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionReprocess()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, HandleRequest(), CorporationHangarLogClear, using(), Perpetuum.RequestHandlers.Corporations

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationPayOut

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), CorporationHangarFolderSectionCreate(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationForceInfo, HandleRequest()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, if(), Perpetuum.Deployers, CreateDeployableItem(), PerpetuumException(), CanDeploy()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, LoadItemOrThrow(), LoadItem(), PerpetuumException(), if()

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawBeam, if()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, CheckAllowedTypesForAddAndThrowIfFailed(), return(), foreach(), if(), HasAccess()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): Guard.cs, IsInRange(), IsTrue(), Open.Nat.Utils, ArgumentNullException(), IsNotNull()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), CalculateValue(), Perpetuum.Modules.ModuleProperties, IsRelated(), AddEffectModifier()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.33
Nodes (6): Zone.cs, foreach(), UpdateUnits(), MeasureUpdate(), if(), UpdateSessions()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), HandleRequest(), Perpetuum.RequestHandlers.Production, if()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, Perpetuum.Zones.Terrains, IAltitudeLayer, GetAltitude(), return(), GetValue()

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, if(), HandleRequest(), StandingList(), Perpetuum.RequestHandlers.Standings

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, using(), if(), Init(), RecalculatePricesAndRenewOrders(), catch()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToAll(), if(), Channel(), GetMember(), SendToOne()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), ArtifactRefresher, Update(), Perpetuum.Services

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, FieldEccmEffectGenerator(), ApplyFieldEffect(), if(), AddProperty(), GetTargetsByPosition()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlopeByArea(), UpdateSlope(), SlopeLayer(), CheckSlope(), for()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay, IRelayStateService

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStopFacility(), Perpetuum.Services.ProductionEngine.Facilities, catch(), OnPBSStartFacility(), using()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, ZoneManager, TryGetPlayer(), Perpetuum.Zones, GetPlayer(), IZoneManager

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit, HandleRequest()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, Perpetuum.RequestHandlers.Mails, MassMailSend, HandleRequest(), using()

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, Perpetuum.Zones.Locking.UnitProperties, if(), CalculateValue(), MaxLockedTargetsProperty()

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, Perpetuum.Units.DockingBases, Visit(), UndockSpawnPositionSelector, SelectSpawnPosition()

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, Perpetuum.RequestHandlers, HandleRequest(), using(), GoodiePackRedeem()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcMessage(), GetMessage(), GetPlayerKiller()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor(), DirectionalScannerAmmo

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), ArtifactScannerAmmo(), if()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, Perpetuum.Collections, LazyLookup(), GetEnumerator(), Contains()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, if(), SocialService, Perpetuum.Services.Social, GetCharacterSocial()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, using(), GangCreate(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, Perpetuum.Items, Open(), LootInfo(), Gift()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine(), using(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Create(), Build(), ToDictionary(), Perpetuum.Items.Templates, Validate()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, ToString(), Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), Threat()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, Perpetuum.RequestHandlers.Markets, MarketTaxChange, HandleRequest(), using()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, DrillerModule(), foreach(), CheckEnablerEffect(), if(), DoExtractMinerals()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, GangModule(), AddProperty(), Perpetuum.Modules, SetupEffect()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, Perpetuum.Zones.NpcSystem.Reinforcements, CreateNpcBossAddSpawn(), INpcReinforcementsRepository, CreateOreNPCSpawn()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), Update(), ToRetreatCombatDroneAI()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, Factory(), Scanner(), OnMineralScanned()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ProductionComponent(), Init(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, if(), ServerInfoService(), Update(), Perpetuum.Services.Relay

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.33
Nodes (6): Wallet.cs, ToString(), Perpetuum.Wallets, OnCommited(), Wallet(), GetBalance()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus(), Perpetuum.RequestHandlers.Corporations, if(), HandleRequest()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, using(), HandleRequest(), TransportAssignmentDeliver

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), _converter(), DelegateConverter(), Perpetuum.Converters

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, if(), HandleRequest(), YellowPagesSubmit()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, WreckBeamBuilder(), Build(), Perpetuum.Units, GetWreckBeamType()

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, CollectComponentsFromMission(), RandomCalibrationProgram(), SetComponents(), foreach(), if()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, PresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, ToString(), DirectPresenceConfiguration()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): SessionID.cs, if(), GetHashCode(), ToString(), int(), Perpetuum.Services.Sessions

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, DelegateLogger(), Perpetuum.Log.Loggers, _logger(), Log()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, RecordActivity(), OnCharacterLogin(), ISeasonService, Perpetuum.Services.Seasons

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, FromLength(), ToString(), Perpetuum, return(), GetHashCode()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), Perpetuum.AdminTool.Settings, if(), ConnectionSettings

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), GetBlockingHeight(), ToString(), CheckConsistency(), PlantRule()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), SendSafeSpawnPoints(), NpcListSafeSpawnPoint

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, AddReader(), CompositeArtifactReader(), GetArtifacts()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, using(), HandleRequest(), ChannelCreate()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Enter(), Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, GetThis(), GetVisibleUnits(), CreateInfoDictionaryForProximityProbe(), UpdateVisibility(), if()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, ReprocessQuery(), if(), CollectReprocessSession(), Reprocessor(), RealMaxSlotsPerCharacter()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, GetValueByPlantType(), switch(), ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, HandleRequest(), MissionSpotPlace, using(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, RemoveMissionStructure, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, HandleMessage(), TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetWeatherMessage(), GetEffect()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), Artifact(), TrainingZoneArtifactReader

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, HandleRequest(), GangInfo(), if(), Perpetuum.RequestHandlers.Gangs

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, OnValidate(), CreateFromDictionary(), OnBuild()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, CachedRobotTemplateReader(), Init()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, HandleRequest(), MarketCleanUp(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), OnStateChanged(), Perpetuum.Modules.EffectModules, CanApplyEffect(), AcceptVisitor()

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, Perpetuum.Services.ExtensionService, ToDictionary(), ToString(), ExtensionInfo()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, Perpetuum.RequestHandlers.Production, if(), ProductionInProgressHandler(), HandleRequest()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, MatchesFilter(), AddSetMemberViewModel(), foreach(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, foreach(), if(), OnOrderTypeFilterChanged(), CanRefresh(), ApplyFilter()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, if(), Create(), EntityFactory(), Perpetuum.EntityFramework

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, DelegateLogEventFormatter(), Format(), Perpetuum.Log.Formatters, _formater()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, using(), HandleRequest(), ChangeModule(), Perpetuum.RequestHandlers

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, Perpetuum.Zones.Finders.PositionFinders, RandomWalkableOnCircle(), GetRandomPos(), CheckResult()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, HandleRequest(), MineralScanResultUploadFromItem, using(), Perpetuum.RequestHandlers

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Clear(), IBeamService, Add(), Perpetuum.Zones.Beams

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, foreach(), return(), if(), PBSEnergyWell(), SaveToDb()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Characters, CharacterSearch

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, Activate(), AcceptVisitor(), GetTeleportDescriptions(), ToDictionary()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Build(), Perpetuum.Zones.Training.Reward, if()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, StackSelection

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneInfo(), Perpetuum.RequestHandlers, HandleRequest(), GetZoneConfigDictionary()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, Perpetuum.RequestHandlers, using(), RequestStarterRobot, HandleRequest()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, if(), Start(), Update(), GangInviteService(), AddInvite()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Templates, RobotTemplateRelationRepository()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEvent, TransactionLogEventBuilder(), Perpetuum.Common.Loggers.Transaction, Builder()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, return(), Perpetuum.Containers, Container, GetOrThrow(), GetContainersWithItems()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, HandleRequest(), ProductionCancel(), Perpetuum.RequestHandlers.Production, using()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), GetTeleportDescriptions(), AcceptVisitor(), Activate(), Perpetuum.Zones.Teleporting

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, Perpetuum.Containers, LimitedBoxContainer, AcceptVisitor(), if()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, Create(), Perpetuum.Containers.SystemContainers, return()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Build(), Packet(), ErrorPacketBuilder()

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, OnPresenceExpired(), if(), OnFlockRemoved(), InterzonePresence(), InterzoneRoamingPresence()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence(), InitStateMachine()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, for(), HandleRequest(), ZoneCopyGroundType(), Perpetuum.RequestHandlers

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), ToInactiveAI(), InactiveAI()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailDeleteFolder, using()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, CompareTo(), Perpetuum.Zones.NpcSystem.AI, GetHashCode(), Node()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), if(), while(), new(), using()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, FieldReactorStabilizerEffectGenerator(), if(), ApplyFieldEffect(), GetTargetsByPosition(), AddProperty()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.33
Nodes (6): Layer.cs, for(), OnAreaUpdated(), Layer(), OnUpdating(), OnUpdated()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), RedeemableItemList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, using(), ProductionMergeResearchKitsMulti(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree, ITechTreeInfoService

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, HandleRequest(), CorporationBulletinModerate(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, using(), HandleRequest(), CorporationHangarSetName, Perpetuum.RequestHandlers.Corporations

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, GenerateArtifacts(), MissionArtifactGenerator(), if(), Perpetuum.Zones.Artifacts.Generators

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, JumpAnywhere(), using()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), Init(), EPBonusEventService(), Dispose(), if()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, EpForActivityDailyLog, foreach(), HandleRequest()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using(), ExtensionTest()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, CorporationTransfer, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, HandleRequest(), using(), CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, Update(), foreach(), return(), if(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), ConsumeAmmo(), CreateBeam(), Perpetuum.Modules.Terraforming, using()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetReimburseInfo, SendReimburseInfo()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, Perpetuum.RequestHandlers, using(), HandleRequest(), ProximityProbeSetName()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, ColoredConsoleLogger(), switch(), Perpetuum.Log.Loggers, Log()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), LoadAutoMarketRowsAsync(), while(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, using(), ExtensionFreeAllLockedEpByCommand(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, GiftOpen(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, MissionAdminTake(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.33
Nodes (6): StackTo.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers, StackTo, catch()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, for(), foreach(), while(), Query(), Perpetuum.Collections.Spatial

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, GetAllRaceExtensions(), GetCharacterDefaultExtensions(), ExtensionReader(), GetEnablerExtensions(), if()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamByDefinition(), if(), GetBeamDelay(), Perpetuum.Zones.Beams

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, if(), CorporationMyStandings(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, IsNullOrEmpty(), Perpetuum, foreach(), if()

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, if(), Perpetuum.Services.MarketEngine, LoadAveragePrice(), MarketAveragePriceEntry()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, if(), PlayerMoveChecker(), PlayerMoveCheckQueue(), catch(), Dispose()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, HandleRequest(), ForceStanding(), using(), Perpetuum.RequestHandlers.Standings

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLoot(), if(), RelicLootGenerator(), RelicLootItems(), GetLootItemBuilder()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, Perpetuum.EntityFramework, if(), DefinitionConfig(), ToDictionary()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSBreakConnection, HandleRequest(), using()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, CachedTechTreeInfoService(), GetNodes(), GetGroupInfos(), Perpetuum.Services.TechTree

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, if(), ZoneKillNPlants, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Sparks

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddRobotTemplateMergeAsync(), if(), foreach(), AddChassisBonusAsync()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, Perpetuum.AdminTool.NewItem, CloneExtendedData, public()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), NewItemRepository(), using(), if()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), if(), ZoneEnvironmentHandler(), for()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, HandleRequest(), ProductionInsuranceList, Perpetuum.RequestHandlers.Production

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, HandleRequest(), MarketListFacilities(), Perpetuum.RequestHandlers.Markets

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, ZoneDisplayMissionSpots(), HandleRequest()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.40
Nodes (5): Behavior.cs, PassiveBehavior(), NeutralBehavior(), RemoteControlledDroneBehavior(), Behavior()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, CharacterRemoveFromCache, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Save(), Perpetuum.Zones.CombatLogs, ICombatLogSaver

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCharacterInvite()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetCredit

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, SystemInfo

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, OnApplyingEffect(), EffectModule(), if(), SetupEffect()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, HandleRequest(), CharacterCorporationHistory, Perpetuum.RequestHandlers

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), for(), Perpetuum

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, AcceptVisitor(), SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentList, HandleRequest()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Load(), ChannelTypesModule, Perpetuum.Bootstrapper.Modules

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, HandleRequest(), CorporationVoteList, Perpetuum.RequestHandlers.Corporations

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo, HandleRequest()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.ProximityProbes, ProximityProbeDeployer()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Perpetuum.Items.Templates, Create(), OnBuild(), OnValidate()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, ServerMessage, HandleRequest(), Perpetuum.RequestHandlers

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, IArtifactLootGenerator, GenerateLoot()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, Perpetuum.Services.Sparks, SparkExtension, ToDictionary()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, SetWithAbsoluteExpiration(), return(), Set(), if()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts(), foreach()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), Perpetuum.Threading, AnonymousDisposable()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, ZoneRemoveObject(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, ProximityProbeList(), HandleRequest()

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, ZoneSelfDestruct(), HandleRequest()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListApplications

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), MineralDistance(), MineralExtractor(), if()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), DoSummon(), SetStartCore(), if()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, PBSDeployer(), CreateDeployableItem()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Perpetuum.Host, if(), Update(), Stop()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), Perpetuum.AdminTool.Views, AutoMarketRawMaterialsView()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionGetPauseTime, HandleRequest()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, WeightedCollection, GetRandom(), Add()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), IntrusionsModule

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods, foreach()

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer(), AcceptVisitor()

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, IPlantHarvester, HarvestPlant()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, DetectionStrengthProperty(), Perpetuum.Units.UnitProperties, CalculateValue()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, ToString(), FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, Build(), Perpetuum.Zones.Locking.Locks, TerrainLockParametersPacketBuilder()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, Perpetuum.Zones.Locking, BuildPacket(), VisitLock(), VisitUnitLock()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, Perpetuum.RequestHandlers.Production, ProductionQueryLineNextRound(), HandleRequest()

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest()

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadAllPackagesAsync(), LoadSeasonUsageAsync()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailNewCount

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, HandleRequest(), ProductionSetInsurance, Perpetuum.RequestHandlers.Production

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, RelayClose(), HandleRequest()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneDebugLOS

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationRoleHistory(), HandleRequest()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarListOnBase

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, Perpetuum.RequestHandlers.Corporations, CorporationGetReputation(), HandleRequest()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSwitchDegrade

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, UnitOptionalProperty(), Perpetuum.Units, PropertyOnPropertyChanged()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, RequestHandlersModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, if(), MiningAmmo(), MiningCycleTimeModifierProperty(), MiningAmmoModifier()

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, ToDictionary(), Points(), Perpetuum.Services.TechTree

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, GetTradeInfo(), ItemTradeInfoBuilder, Perpetuum.Services.Trading, ToDictionary()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, CalculateValue(), Perpetuum.Items, InfoProperty()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, NullArtifactGenerator, GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, ISparkExtensionsReader, GetAllBySparkID(), Perpetuum.Services.Sparks

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, Perpetuum.Services.Social, GetCharacterSocial()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, GenerateArtifacts(), IArtifactGenerator, Perpetuum.Zones.Artifacts.Generators

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, Perpetuum.AdminTool.Editing, IPendingChange, ToSql()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IZoneRequest, Perpetuum.Host.Requests, IRequest

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, ILogger, Log()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), ConsumeAmmo(), if(), Perpetuum.Zones.PBS

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), return(), GetByLevel(), BuildConstructionAmmoLoot()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Perpetuum.Log, ILogEventFormatter, Format()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, Perpetuum.Services.Daytime, OnNext(), GameTimeObserver()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, Perpetuum, return(), if()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), if(), GetEnumerator(), foreach()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), foreach(), Perpetuum.Services.Sparks, Get()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionResearchQuery()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, ServerInfoGet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, GetIntrusionStabilityLog()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), TriggerMissionStructure, Perpetuum.RequestHandlers.Zone

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketGetMyItems()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawAllTargetsOnZone(), if(), foreach(), DrawEntriesOnBitmap()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, ZoneGetBuildings, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetQueueInfo

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetPlantsMode

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, ZoneListPresences, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, PerpetuumException(), GetAll(), if(), VolunteerCEORepository()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, HandleRequest(), ChannelSetMemberRole(), Perpetuum.RequestHandlers.Channels

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, ChannelJoin(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), GetSuppliedItem(), ItemSupply(), foreach()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Enter(), Update(), Perpetuum.Zones.NpcSystem.AI, ToHomeAI()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionForceEnd()

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), using()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers(), Perpetuum.Items, GetPropertyModifiers()

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, if(), WriteLog(), ReturnToHomePosition(), AttackCombatDroneAI()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, Perpetuum.AdminTool.Editing, RawSqlChange(), ToSql()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), AllianceGetDefaults(), Perpetuum.RequestHandlers

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceRoleHistory

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Quit, HandleRequest(), Perpetuum.RequestHandlers

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), for(), DrawRamp(), if()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, foreach(), Build(), Create()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, OnSelectedPickItemChanged(), if(), Perpetuum.AdminTool.Packages

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Perpetuum.Items, Paint(), Activate()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, Perpetuum.RequestHandlers, LoadAccount(), SignIn()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ItemResearchLevel

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), if(), CheckParentRobot(), CheckParentRobotAndThrowIfFailed()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, Exit(), ToInactiveAI(), AttackHostile(), WriteLog()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Perpetuum.Network, Post(), using()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, Perpetuum.RequestHandlers, HandleRequest(), FreshNewsCount

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, ToDictionary(), Perpetuum.Services.TechTree, TechTreeGroupInfo

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), SocialFriendRequest, Perpetuum.RequestHandlers.Socials, HandleRequest()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, Perpetuum.RequestHandlers, DecorCategoryList, HandleRequest()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, CalculateValue(), LockingTimeProperty(), Perpetuum.Zones.Locking.UnitProperties

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, catch(), if(), OnPropertyChanged(), TryAdd()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, EpForActivityLogger, Perpetuum.Accounting, BuildCommand()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), if(), Perpetuum

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): MappingException.cs, ArgumentNullException(), GetObjectData(), if(), Open.Nat.Exceptions

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), foreach(), EndMassProduction(), return()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Perpetuum.Builders, Build(), IBuilder

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, Perpetuum.Zones.PBS, NodeAttackedEventArgs(), PBSEventArgs()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.40
Nodes (5): Trade.cs, TransferCredit(), Trade(), if(), foreach()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), Perpetuum.Zones, IUsableItem

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, MissionsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter, WriteRobotPrices(), Perpetuum.Services.MarketEngine

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Perpetuum.EntityFramework, IDynamicProperty, Clear()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownState()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), if(), ContainerHelper(), GetWithItems()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, HandleRequest(), SetMaxUserCount()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionData()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, Perpetuum.RequestHandlers, HandleRequest(), PBSGetLog

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, NewsCategory(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelTalk()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterDeselect()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, SparkList(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, ProductionInsuranceQuery(), HandleRequest()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, SeasonModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, ZoneRequestHandlersModule, Load()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, ConsoleLogger(), Log()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, LoggerCache(), Perpetuum

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, ICoreRecharger, Perpetuum.Units, RechargeCore()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, TransportAssignmentLog, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, RobotTemplateRelationData(), if(), LoadChassisBonusesAsync(), Perpetuum.AdminTool.NewRobot

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentContainerInfo

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, Visit(), IEntityVisitor

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForgeQuery()

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailList

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState, HandleRequest()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Stop(), Update(), Perpetuum.Zones.Terrains, Factory()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), ZoneSetPlantSpeed, Perpetuum.RequestHandlers.Zone

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), AllianceDescription, Perpetuum.Groups.Alliances

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, ResponseMessageBase(), Open.Nat.Upnp, GetNode()

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), foreach(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, return(), if(), EconomyRepository(), using()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), GetCommands, Perpetuum.RequestHandlers

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, AcceptVisitor(), OnAction(), Perpetuum.Modules, AddProperty()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, AccountList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, MissionArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, GetArtifacts()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor(), LiquidLayer()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketSetState()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationData(), Perpetuum.AdminTool.NewRobot, LoadFromClone()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, TransportAssignmentListContent, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, IRiftManager, Perpetuum.Services.RiftSystem, Update()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI(), InitSelector()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, EconomyMoneySupplyViewModel(), RefreshAsync(), CanRefresh(), Perpetuum.AdminTool.ViewModels

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, IFittingPresetRepository, DeleteById(), Perpetuum.Robots.Fitting

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZonePBSTest

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, ToMaterialType(), GetName()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew(), HandleRequest()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, ChangeApplier(), ExecuteAsync(), Perpetuum.AdminTool.Editing

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, MineralScanResultList, Perpetuum.RequestHandlers, HandleRequest()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, Perpetuum.Host.Requests, ZoneRequest(), Request

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), foreach(), Perpetuum.Zones

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Perpetuum.Zones.Beams, Build(), BeamPacketBuilder()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, ToXml(), CreatePortMappingRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, CombineHashCodes(), return(), Perpetuum

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, OnAction(), SiegeHackModule(), Perpetuum.Modules

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), Node(), NormalRoamingPathFinder(), if()

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.40
Nodes (5): Creature.cs, UpdateVisibility(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), if()

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery(), HandleRequest()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, ToString(), SAPInfo(), Perpetuum.Zones.Intrusion

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, if(), SendProgressToPlayer(), SpecimenProcessingSAP(), SiegeItem()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators, GetNonPersistentArtifactIds()

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, CreateInstanceCore(), BindingProxy

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), if(), while(), Perpetuum.AdminTool.Entities

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, GoodiePackList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsHostile(), IsCommandBotPrimaryLock(), CombatDrone(), if()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, ToDictionary(), AccountTransactionLogEvent(), Perpetuum.Accounting

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, ProductionRepairQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent(), ToDictionary()

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, AddToDictionary(), TransferToConnections(), ICorePumpHandler, Perpetuum.Zones.PBS

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentConfig()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, CreateUpdatePacket(), Update(), Perpetuum.Services.Weather, getWeatherState()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, AddAvailablePointsToDictionary(), UpdatePoints(), Perpetuum.Services.TechTree, GetAvailablePoints()

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionGetSupply, HandleRequest()

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, Perpetuum.RequestHandlers, ItemCount(), HandleRequest()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Init(), GetThresholds(), Perpetuum.Robots.EquipmentSets, GetSetIdsForDefinition()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage(), ToString()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnDispose(), OnNext(), OnCompleted()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), ProductionFacilityOnOff(), Perpetuum.RequestHandlers.Production

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Dispose(), Perpetuum.Log.Loggers, Log(), BufferedLogger()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, IRobotTemplateRepository, Perpetuum.Items.Templates, DeleteByID()

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI, SetPrimaryDwellTime(), InitSelector()

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), Open.Nat.Upnp, UpnpNatDeviceInfo()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, Perpetuum.RequestHandlers.Characters, CharacterGetMyProfile, HandleRequest()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), PerpetuumException(), using()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), Perpetuum.Units, UnitUpdatePacketBuilder()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, PunchBag, Perpetuum.Zones.PunchBags, ToDictionary()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetAlliedTurretsByPlayers(), GetGangMembersByGangId(), Perpetuum.Zones, foreach()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, RawSqlChange(), StripPartRefKeys(), Perpetuum.AdminTool.NewRobot, Build()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, Perpetuum.RequestHandlers.Production, ProductionServerInfo(), HandleRequest()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, ServerShutDownCancel(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, Perpetuum.Zones.NpcSystem.SapAttackers, ISapAttackersRepository, CreateSapAttackersSpawn()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Extension(), using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, GeoScannerAmmo(), CalculateValue(), AddProperty(), Perpetuum.Zones.Scanning.Ammos

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, NpcReinforcements(), GetNextPresence(), for(), NotImplementedException()

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationAlias()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), if(), GetModifiers(), Perpetuum.Modules

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, if(), foreach(), SetStatus(), catch()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), ConvertTo(), ToDictionary(), GetAllByCorporation()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, if(), OnPropertyChanging(), Clear()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Terrain, GetMaterialLayer(), GetLayerByType(), Perpetuum.Zones.Terrains

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, Perpetuum.RequestHandlers.Zone, TeleportToZoneObject, HandleRequest()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, Perpetuum.RequestHandlers, SignInRequestHandler(), LoadAccount(), HandleRequest()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, Perpetuum.Services.Standing, ToDictionary(), StandingLogEntry

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Perpetuum.Collections.Spatial, ToString(), Cell()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxTargetingRangeProperty()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnAction(), OnTargetScanned(), if()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, AllianceGetMyInfo, HandleRequest()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Contains(), Perpetuum.Services.Sessions, ISessionManager, Get()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelBan()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), PBSMiningTower, Perpetuum.Zones.PBS.EffectNodes

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), catch(), TimeoutException(), ArgumentOutOfRangeException()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.40
Nodes (5): IntRange.cs, GetHashCode(), if(), return(), Perpetuum

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, IntIDGenerator(), GetNextID()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), OnBuild(), ItemTemplate(), if()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.40
Nodes (5): Chat.cs, if(), HandleRequest(), catch(), Perpetuum.RequestHandlers

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDelete()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationAcceptApplication

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), OnAction(), switch(), OnRepair()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, Perpetuum.RequestHandlers.Intrusion, GetStabilityBonusThresholds, HandleRequest()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, EPBoost, Activate(), Perpetuum.Items

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, foreach(), Start(), Update(), Perpetuum.Zones.Movements

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, CreateRobotFittingPresetFromRecord(), DeleteById(), GetAll(), Get()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, using(), Perpetuum.RequestHandlers.TechTree, HandleRequest(), foreach()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), ChannelGlobalMute, Perpetuum.RequestHandlers.Channels

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, IFinder, Find(), Perpetuum

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentList, HandleRequest()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), if(), IsHostile(), LockHostile()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.40
Nodes (5): Hostile.cs, CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging, return(), AddThreat()

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetInsurance

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), GetZone(), ContainsZone(), foreach()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, Perpetuum.Services.Relay, ILoginQueueService, EnqueueAccount()

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetByPresence(), IRandomFlockReader

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, return(), Remove(), Perpetuum, ToInsertString()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), ToArea(), Position(), Contains()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, AutoActivatedTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationTransactionHistory

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailNewCount

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, DoNextRound(), NextRoundProduction(), Perpetuum.Services.ProductionEngine

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, Perpetuum.Zones.NpcSystem.Flocks, ISmartCreatureGroup, AddDebugInfoToDictionary()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionGetAll()

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, HandleRequest(), EPBonusEvent()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoStrictDefinitionFlocks(), if(), DoSelectNpcsFromPool(), CreateAndAddFlock()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, CharactersOnline()

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, Perpetuum.Zones.NpcSystem, if(), GetEpForNpc()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, CorporationBulletinDetails(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsSet

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinNewEntries()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), Perpetuum.Zones.Terrains, for(), OnUpdating()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage, Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, catch(), OnIsLoadingChanged(), if(), foreach()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorHarvestingAmountProperty()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, GetCalibrationDefault(), foreach(), GetResearchLevel(), if()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ProductionRefreshInfo, ToString()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), GetCapacityInfo(), ToDictionary()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay, if(), SendStateToClient()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetCorporation(), SetContainer()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, if(), foreach(), GetDecalibration(), ProductionDataAccess()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, HandleRequest(), ExtensionLearntList, Perpetuum.RequestHandlers.Extensions

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, LookUpContainerForMissionDeliverItems(), if(), foreach(), DeliverMissionByTargetList()

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Collect(), if(), Perpetuum.Services.ProductionEngine, Factory()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, HandleRequest(), GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), SetupEffect(), Perpetuum.Modules, if()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, Perpetuum.RequestHandlers, HandleRequest(), TeleportList()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, GetCommandByText(), Commands()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, ToDictionary(), InsurancePrice, Perpetuum.Services.Insurance

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), CreateHighScoreFromRecord(), HighScore(), if()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionGetCPRGFromLineQuery()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, Perpetuum.Services.Sparks.Teleports, ToDictionary(), SparkTeleport

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, Perpetuum.RequestHandlers.Zone, UseItem, HandleRequest()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, Node(), FreeRoamingPathFinder(), catch(), if()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), DeclareIdVar(), Perpetuum.AdminTool.Export

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, if(), Reset(), Perpetuum.Timers, Update()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, Perpetuum.Units, if(), TagHelper

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, HandleRequest_old(), using()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, if(), Visit(), CheckAccess(), ContainerAccessChecker()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, EffectInfo(), ToDictionary()

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, if(), GetExternalIPAddressResponseMessage()

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): IState.cs, AnonymousState(), Exit(), Update(), Enter()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), if(), ProcessCreditPayments(), ProcessCreditQueue()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, BuildCommand(), AccountTransactionLogger, Perpetuum.Accounting

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation(), HandleRequest()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, foreach(), MiningLogHandler(), WriteMiningLogToSql(), if()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, foreach(), StartRetreatPath(), if(), FleeAI()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, OnProcessReceivedRawData(), OnProcessOutputPacketData(), Perpetuum.Network, for()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, IArgument, Check(), Perpetuum

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, IIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, CalculateValue(), Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorDamageProperty()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, Perpetuum.AdminTool.Entities, ParentOf(), ContainsOrEquals()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), ComputeDeleteChanges(), StringEqualsNullSafe(), Perpetuum.AdminTool.Editing

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), GetEffects(), Perpetuum.RequestHandlers

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, ServerShutDown(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, IRandomFlockSelector, Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, MailEventReport(), SendMail(), SendWelcomeMail(), if()

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Log(), NullLogger, Perpetuum.Log.Loggers

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, IUnitVisibility, GetLineOfSight()

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onRollback(), _onCompleted(), AnonymousEnlistmentNotification(), Create()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, IConverter, Convert()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, ICustomDictionary, GetDictionary(), catch()

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, RobotTemplateEditorEntity, EntityAttributeFlags()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, AlarmStart

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, OnUpdate(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository, GetAllByPresence()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), using()

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneCreateGarder

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, MissionReloadCache(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, PerpetuumException(), HandleRequest(), using(), Perpetuum.RequestHandlers.Gangs

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesGet()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, Update(), IsPresenceInSpawningState(), GetSpawnPosition()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, CharacterSetBlockTrades, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, HandlePBSEvent(), Perpetuum.Zones.PBS, IPBSEventHandler

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, Perpetuum.Items.Ammos, CalculateValue(), AmmoProperty()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return(), CompareTo(), AddIndustrialValue()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), Perpetuum.Services.ProductionEngine, ProductionDecalibration()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, CalculateValue(), OnPropertyChanging(), Perpetuum.Units.UnitProperties, CalculateArmorByPercentage()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), ZoneServerMessage, Perpetuum.RequestHandlers.Zone

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, Perpetuum.Units.UnitProperties, ArmorMaxProperty(), OnAfterPropertyChanging()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, CharacterListNpcDeath, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDeselect(), HandleRequest()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, CharacterForceDisconnect(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, Perpetuum, IMessage, ToBytes()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), Perpetuum.Services.HighScores, HighScore()

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, catch(), TestOne(), for(), Perpetuum.Services.MissionEngine

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Create(), IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), IMineralNodeGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), ILayerAction, Perpetuum.Zones.Terrains

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, LongIDGenerator, Perpetuum.IDGenerators, GetNextID()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, if(), foreach(), OnBuild(), Perpetuum.Items.Templates

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionLineList()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator, Compute(), Perpetuum.Robots.EquipmentSets

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, ProductionFacilityDescription(), HandleRequest()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, MissionListRunning(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, if(), CreateAndConfigureRcu(), Perpetuum.Modules, SetupEffect()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), catch(), Perpetuum.AdminTool.Data

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorRetreatProperty()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), OnRemoved(), foreach(), if()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationGetMyInfo

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, CorporationInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarRentPrice

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValue(), ToString()

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, CorporationApply(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, EpForActivityLogEvent(), ToDictionary()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetCharacter(), SetInvolvedCharacter(), Perpetuum.Accounting.Characters

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, if(), foreach()

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, AddProperty(), ExplosionRadiusProperty(), if(), MissileWeaponModule()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Upsert(), Perpetuum.Services.EventServices, IDiscordPinStateRepository

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelKick()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelMyList()

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, ChannelSetPassword(), HandleRequest()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase, HandleRequest()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetHomeBase

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CreateNewCharacter(), _characterFactory()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCorrectNick()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, if(), GetExpiredVolunteers(), SendVolunteerStatusToMembers(), VolunteerCEOService()

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetTopic()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId(), if()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), CorporationMember, Perpetuum.Groups.Corporations

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, GetDistances, HandleRequest()

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorArmorMaxProperty(), CalculateValue()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, CorporationNameHistory, HandleRequest()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList(), HandleRequest()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, DeselectCharacter(), Perpetuum.Services.Sessions, HasFreeSlot()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, EntityEnvironmentDescription(), ConvertTilesToList(), LoadEnvironmentSql(), Perpetuum.Zones.Environments

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, Load(), MtProductsModule, Perpetuum.Bootstrapper.Modules

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, Perpetuum.RequestHandlers.Mails, MassMailList, HandleRequest()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayOpen()

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailSend

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers, if()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinList()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkTeleportList()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, SocialGetMyList, HandleRequest(), Perpetuum.RequestHandlers.Socials

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeCancel()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), foreach(), HarvestLogHandler(), WriteHarvestLogToSql()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, HandleRequest(), StandingHistory(), Perpetuum.RequestHandlers.Standings

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), PbsModule, Perpetuum.Bootstrapper.Modules

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), MissionListAgents(), Perpetuum.RequestHandlers.Missions

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, _onSubscribe(), AnonymousObservable(), Perpetuum.Reactive

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarClose(), HandleRequest()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, CorporationListMyApplications, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetSpecificPortMappingEntryRequestMessage()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, GetEnums, Perpetuum.RequestHandlers, HandleRequest()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, MissionEventInfo(), IsDefinitionMatching(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Add(), GetEnumerator(), LazyDictionary(), Remove()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, ReloadStandingForCharacter()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSetPauseTime

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, foreach(), PseudoThreatManager(), lock(), CleanExpiredThreats()

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, foreach(), GetJoinChannelData(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, using(), OnGathererMaterial(), foreach(), GenerateHeat()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), TotalOut(), OnPropertyChanged(), foreach()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription, ToDictionary()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionSpawnComponents()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, if(), Perpetuum.Data, OnCommited(), catch()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, CharacterProfile, Perpetuum.Accounting.Characters, ToDictionary()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, GetOrThrow(), Build(), Robot

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetPointParameters()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesDelete()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, SetPauseInFacility(), NotifyClient(), if(), foreach()

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), GetMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, DataRecordStepper(), Perpetuum.Data

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), CharacterSetMoodMessage, Perpetuum.RequestHandlers.Characters

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, SafeSpawnPoint, ToDictionary(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, HandleRequest(), ZoneNpcFlockKill, Perpetuum.RequestHandlers.Zone

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionComponentsList()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Perpetuum.Items.Extensions, Combine()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, DefaultLogEventFormatter, switch(), Format(), Perpetuum.Log.Formatters

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, if(), InformAffectedCharacters(), GiveExtensionPointsToAccounts(), foreach()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, Perpetuum, while(), if()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, ToXml(), GetGenericPortMappingEntry()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, HandleRequest(), ZoneUpdateStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, DisplaySpots(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetState()

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetInfo, HandleRequest()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, ZoneMissionInProgress(), if(), switch()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), if(), AddEffectModifier()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), UpdateUnitVisibility(), OnUnitVisibilityUpdated()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, SendStateToAll(), RelayStateService(), CreateStateMessageBuilder()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, WriteLog(), HomingAI(), if()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, Perpetuum.AdminTool.Economy, EconomySnapshotRow

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitTerrainLock(), VisitUnitLock(), Perpetuum.Zones.Locking

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), Equals(), New()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, EconomyMoneySupplyData, Perpetuum.AdminTool.Economy

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, Perpetuum.AdminTool.Economy, EconomyListingAgeBuckets

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), TradeItem(), AddItemTradeInfo()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, OnStateChange(), if(), EnvironmentalEffectHandler()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, CalibrationDefault(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), Perpetuum.Services.Channels, CreateAndJoinChannel()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Build(), Perpetuum.Robots

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Generate(), Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), Equals(), ItemInfo()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetProductInfos(), GetByAccountTransactionType(), Perpetuum.Accounting

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Perpetuum.Comparers, GetHashCode(), Equals()

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketOrdersView()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, Perpetuum.Accounting, IMtProductRepository

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, Add(), if(), QuadTree()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetPortMappingEntryResponseMessage()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, RandomMission(), if(), CheckForBrokenLinks()

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), OnRemoveStatClick(), if()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, Perpetuum.AdminTool.Templates, LoadAllAsync(), while()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, if(), Perpetuum.Zones.RemoteControl, AcceptVisitor()

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), if(), GetAffectedTargetsRecursively()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), EnlistVolatile(), OnCompleted()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, Perpetuum.Services.MissionEngine.TransportAssignments, ToDictionary()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), OnBalanceUpdating(), if()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, ToRange(), Perpetuum

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), if(), Equals()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, RandomWalkMineralNodeGenerator(), NullGenerator

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, return(), if(), foreach()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, if(), foreach(), Perpetuum.Services.ExtensionService

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), ConstructionModule(), DoConstruct()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), TerraformableAltitude(), BarrierInfo()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), if(), foreach()

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, PBSControlTower, Perpetuum.Zones.PBS.ControlTower

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfiguration

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TrySetPrimaryLock(), TargetMostHated()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), if(), Hostile()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), CheckDeploymentAndThrow(), MobileWorldTeleport()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), if(), foreach()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, if(), CreateDeployableItem()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, MobileStrongholdTeleport(), if(), CheckDeploymentAndThrow()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), foreach(), RoamingState()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, if(), TranslationStore(), foreach()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), IsPassed(), action()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, AppSession, Perpetuum.AdminTool

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), PerpetuumException(), TechTreeUnlock()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddTemplateRelationRowViewModel()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, if(), ToGatheringIndustrialDroneAI(), GuardIndustrialDroneAI()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, Perpetuum.Services.Standing, StandingInfo()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, if(), EscortCombatDroneAI(), WriteLog()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Standings

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), FlockRepository(), LoadPresencePicksAsync()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, TimedProcess(), ProcessDecorator(), Update()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), foreach(), RefreshDerivedAsync()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, QueueSave(), if(), OnPropertyChanged()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), TimeRange(), if()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, if(), Flush(), OnFlushing()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, TeleportStrategyFactories, Perpetuum.Bootstrapper

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, GetLastOnline(), Perpetuum.Host

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, PerpetuumException(), GetRobotInfo(), if()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, if(), Perpetuum

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, Perpetuum.Collections, WeightedEntry()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), OnIsLoadingChanged(), catch()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, Perpetuum.Zones.Effects.ZoneEffects, GetHashCode(), if()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): IntRange.cs, ToString(), IntRange(), Equals()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, if(), SparkRepository(), GetAll()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, if(), catch(), ReloadAsync()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, Multiply(), if(), ToHumanTimeString()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), if(), PerpetuumException()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, IsInRange(), OnSpawned(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), TechTreeNode(), Equals()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, if(), GuardCombatDroneAI(), ToAttackCombatDroneAI()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Perpetuum.Services.TechTree, Kernel

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, if(), WriteNPCStateAnnouncerLog(), NpcStateAnnouncer()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, SetBonusThreshold(), Perpetuum.Robots.EquipmentSets

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, Perpetuum.AdminTool.NewItem, PointTypePickItem()

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, Perpetuum.EntityFramework, IEntityFactory, IEntityServices

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, HandleRequest(), GetItemSummary, Perpetuum.RequestHandlers

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), CustomDictionary(), foreach()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, RobotTemplate(), if(), foreach()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), UnitScanner(), AddScannedItem()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, GetTargetsByPosition(), OnEffectRemoved(), if()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Dispose(), AddError(), Perpetuum.Items

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, IOptionalProperty, Perpetuum.Units

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, RobotComponentTemplate(), if(), foreach()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, Perpetuum.Modules.EffectModules, ExcavatorModule(), SetupEffect()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), OnPropertyChanged(), catch()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), Equals(), if()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, RebuildAmmoPicks(), foreach(), if()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, TemplatePickItem, Perpetuum.AdminTool.Common

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ModuleProperty(), ApplyEffectModifiers(), if()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, if(), WriteEnvironmentToSql(), ConvertFromString()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, TrainingZone(), Perpetuum.Zones

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, SupportModuleActivator(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, if(), MissionFilter(), foreach()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), Coin(), CreateICSCoin()

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, CorporationData(), Select(), if()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, CharacterSocial(), LoadFromDb(), if()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, OnApplyingEffect(), AddProperty(), SensorBoosterModule()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, LockPacketBuilder(), VisitTerrainLock(), AppendTo()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, WriteToStream(), TryGetOptionalPropertiesForLooting()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), if(), Equals()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), if(), OnDebugLOS()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), ExtensionRemoveLevel(), foreach()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, return(), ItemHelper(), CreateItem()

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, Perpetuum.Items, GetPropertyModifier(), TryGetPropertyModifier()

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnRift(), StrongholdRiftManager(), SpawnAll()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged, Perpetuum.Units

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Equals(), Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, Perpetuum.Zones.PunchBags, PunchBagDeployer()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, if(), AddProperty(), ConfirmRetreat()

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, if(), OnPropertyChanged(), RefreshAvailableMaterials()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), if(), while()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, NewRobotRepository(), ChassisBonusRow(), while()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, CreateMessageToClient(), PerpetuumException(), using()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView(), Perpetuum.AdminTool.Views

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, if(), ReownDefaultStructure(), BaseReown()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), if(), EscortIndustrialDroneAI()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), if(), CharacterCreate()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, Perpetuum.Zones, AddDynamicPresenceToPosition()

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), ItemDeployer(), LogTransaction()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, OnUpdated(), if(), GetOrAdd()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, if(), Perpetuum.RequestHandlers, catch()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), RiftsModule, Perpetuum.Bootstrapper.Modules

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, RandomIDGenerator, Perpetuum.EntityFramework, Fix()

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), Equals(), if()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), BuildInsert(), RawSqlChange()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, TechTreeGroupPickItem(), Perpetuum.AdminTool.NewItem

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), WebberModule(), OnError()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, ZoneFixPBS, HandleRequest()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), SetGroundTypeWithCircle(), if()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), Create(), RobotInventoryTemplate()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, if(), ProductionDescription(), foreach()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, if(), StationaryCombatAI(), FindHostiles()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, Create(), if(), ModuleTemplate()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), if(), PackageItemPickItem()

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, if(), RebuildAvailableFields(), foreach()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, if(), SendPacketToGang(), GetGangMembers()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), AddProperty(), SensorDampenerModule()

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, ArgumentOutOfRangeException(), if(), CorporationHandler()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, Perpetuum.Zones.Blobs, IBlobableUnit

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerModule(), SensorJammerEventArgs()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, for(), if(), MineralScanResultBuilder()

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.AutoMarket

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, BlobEmitter()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): Logger.cs, Info(), Warning(), Log()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog(), SaveToDb()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), SendDayTimeNotification(), GameTimeService()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, ApplyEffectToTargets(), if(), SetupEffect()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), if(), Get()

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), AddReactorInfo(), PBSReactor()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), Perpetuum.AdminTool.Editing, foreach()

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), if(), WallBuilderModule()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, UpdateStatus(), catch(), if()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), for(), while()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogEvent

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, if(), RetreatCombatDroneAI(), WriteLog()

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), InterlockedAddWithOverflowCheck(), if()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence, IRandomStaticPresence

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, ResetDynamicDespawnTimer(), InitStateMachine(), RandomSpawningExpiringPresence()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, MaterialPickItem(), Perpetuum.AdminTool.Seasons

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Perpetuum.Zones.Movements, Start(), Update()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, Perpetuum.AdminTool.Settings, AppSettings

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, NpcReinforcementsMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, Perpetuum.EntityFramework, IEntity

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, DiscordPinnableMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), ToString(), OnPropertyChanged()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), SaveLayer(), IntervalLayerSaver()

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketCoveredMaterialRow

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.50
Nodes (4): GZip.cs, Perpetuum, fixed(), Decompress()

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, NullCoreRecharger, CoreRecharger

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, HandleRequest(), ZoneCreateTeleportColumn, Perpetuum.RequestHandlers.Zone

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), Perpetuum.Zones.Artifacts.Scanners, CreateArtifactScanner()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSGetNetwork

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCheckRoaming

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, CharacterSelect(), PerpetuumException(), if()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): Chat.cs, _chatLoggerFactory(), Chat(), GetChatLogger()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, ToAggressorAI(), if(), StationaryIdleAI()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, HybridRobotBuilder(), if(), return()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), if(), ItemShopEntry()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy(), if()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Perpetuum.Threading, Dispose()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), while(), Perpetuum.Players

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), while(), PackageRepository()

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2463 - "Entity (Community 2463)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2461 - "Entity (Community 2461)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2464 - "Entity (Community 2464)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, PortMapper.cs, Open.Nat

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, ThreatType.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcTemplateType.cs, NpcTemplateType.cs

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): MessageConstants.cs, Perpetuum, MessageConstants.cs

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, MiningAmountModifierProperty(), AddEffectModifier()

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2536 - "Entity (Community 2536)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, if(), RechargeCore()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, GetFacilityPoint(), OutpostReprocessor()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, TerrainControlFlags.cs, TerrainControlFlags.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, SeasonServiceLocator.cs, Perpetuum.Services.Seasons

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, Perpetuum.Zones.Terrains.Materials, MaterialType.cs

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, TechTreePointsHandler(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 1.00
Nodes (3): EffectType.cs, EffectType.cs, Perpetuum.ExportedTypes

### Community 2416 - "Entity (Community 2416)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2430 - "Entity (Community 2430)"
Cohesion: 1.00
Nodes (3): NpcSpecialType.cs, NpcSpecialType.cs, Perpetuum.Zones.NpcSystem

### Community 2429 - "Entity (Community 2429)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs, AddKeyViewModel.cs

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, if(), PlayerMovement()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, Perpetuum.Services.Mail, PreMadeMailNames.cs

### Community 2419 - "Entity (Community 2419)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, CycleTimeProperty(), if()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.MissionEngine, MissionEnums.cs, MissionEnums.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonActivityType.cs, SeasonActivityType.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): GZip.cs, Compress(), using()

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, AddProperty(), TacticalRemoteControllerModule()

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, if(), PathMovement()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, foreach(), if()

### Community 2576 - "Entity (Community 2576)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2577 - "Entity (Community 2577)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, LootContainerType.cs, Perpetuum.Services.Looting

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, MailFolder.cs, Perpetuum.Services.Mail

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, if(), EnergyNeutralizerModule()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relics.Relics, Relic.cs, Relic.cs

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, InsuranceType.cs, Perpetuum.Services.Insurance

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, Perpetuum.Units, UnitUpdateTypes.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): ProductionEnums.cs, Perpetuum.Services.ProductionEngine, ProductionEnums.cs

### Community 2448 - "Entity (Community 2448)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): SocialState.cs, Perpetuum.Services.Social, SocialState.cs

### Community 2445 - "Entity (Community 2445)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, CombatLogType.cs, CombatLogType.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Modules, SlotFlags.cs, SlotFlags.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 1.00
Nodes (3): TradeState.cs, TradeState.cs, Perpetuum.Services.Trading

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 1.00
Nodes (3): Perpetuum, Keywords.cs, Keywords.cs

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs, PBSConnectionType.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2523 - "Entity (Community 2523)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSLogType.cs, PBSLogType.cs

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Collections.Spatial, GridDistricts.cs, GridDistricts.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, ContainerAccess.cs, Perpetuum.Containers

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2503 - "Entity (Community 2503)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, CreateWithRandomEID(), Create()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, PresetCorporationRoles.cs, PresetCorporationRoles.cs

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): ChannelCommand.cs, ChannelCommand.cs, Perpetuum.Services.Channels

### Community 2440 - "Entity (Community 2440)"
Cohesion: 1.00
Nodes (3): NpcState.cs, NpcState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2438 - "Entity (Community 2438)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2442 - "Entity (Community 2442)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, SapState.cs, SapState.cs

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2439 - "Entity (Community 2439)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): Program.cs, Perpetuum.ServerService2, Program

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, Perpetuum.Robots, RobotComponentType.cs

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, if(), PropertyModifierCollection()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, TeleportGetChannelList(), if()

### Community 2625 - "Entity (Community 2625)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2642 - "Entity (Community 2642)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): EquipmentSetRow.cs, EquipmentSetRow.cs, Perpetuum.AdminTool.EquipmentSets

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, WellKnownConstants.cs, Open.Nat.Utils

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelType.cs, ChannelType.cs

### Community 2644 - "Entity (Community 2644)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelNotify.cs, ChannelNotify.cs

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2641 - "Entity (Community 2641)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, NewComponentRow.cs, Perpetuum.AdminTool.NewItem

### Community 2683 - "Entity (Community 2683)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs, EnablerExtensionRow.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): TechTreeGroup.cs, TechTreeGroup.cs, Perpetuum.ExportedTypes

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, Perpetuum, ErrorCodes.cs

### Community 2678 - "Entity (Community 2678)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, NewStatRow.cs, Perpetuum.AdminTool.NewItem

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs, PropertyModifierRow.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, PmpConstants.cs, Open.Nat.Pmp

### Community 2672 - "Entity (Community 2672)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, Perpetuum, EpForActivityType.cs

### Community 2671 - "Entity (Community 2671)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, SortChildren(), foreach()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, if(), foreach()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, BuildFileName(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, BeamType.cs, BeamType.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, foreach(), if()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, ArtifactType.cs, Perpetuum.ExportedTypes

### Community 2489 - "Entity (Community 2489)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, if(), CorporationLeave()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, AggregateFormula.cs, Perpetuum.ExportedTypes

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, if(), ArtifactLootGenerator()

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, Perpetuum.Zones.Intrusion, IntrusionEvents.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): MaterialProbeType.cs, MaterialProbeType.cs, Perpetuum.Zones.Scanning

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2594 - "Entity (Community 2594)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneEnterType.cs, ZoneEnterType.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 1.00
Nodes (3): ZoneCommand.cs, ZoneCommand.cs, Perpetuum.Zones

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2593 - "Entity (Community 2593)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Services.TechTree

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs, Perpetuum.Zones.Training

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, Perpetuum.Zones.Locking.Locks, TerraformDirection.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, if(), ClosestWalkablePositionFinder()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, GetFacilityType(), PBSResearchKitForgeEnablerNode

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, Perpetuum.Zones.Terrains, TerrainCondition.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, if(), MiningProbeRangeProperty()

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockType.cs, LockType.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 1.00
Nodes (3): CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, LandMineDeployer(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, if(), PBSProductionFacilityNodeHelper()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, Perpetuum.Zones.Intrusion, StabilityBonusType.cs

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2556 - "Entity (Community 2556)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2618 - "Entity (Community 2618)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs

### Community 2613 - "Entity (Community 2613)"
Cohesion: 1.00
Nodes (3): NewBonusRow.cs, NewBonusRow.cs, Perpetuum.AdminTool.NewRobot

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs, PlantType.cs

### Community 2619 - "Entity (Community 2619)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2612 - "Entity (Community 2612)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, DefinitionNames.cs, DefinitionNames.cs

### Community 2616 - "Entity (Community 2616)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 0.67
Nodes (3): Mapping.cs, Mapping(), if()

### Community 2604 - "Entity (Community 2604)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): Open.Nat.Upnp, UpnpConstants.cs, UpnpConstants.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, EffectCategory.cs, Perpetuum.ExportedTypes

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2651 - "Entity (Community 2651)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2662 - "Entity (Community 2662)"
Cohesion: 0.67
Nodes (3): StackTo.cs, if(), using()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): BeamState.cs, Perpetuum.Zones.Beams, BeamState.cs

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Relay, RelayState.cs, RelayState.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2658 - "Entity (Community 2658)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, ExtensionNames.cs, ExtensionNames.cs

### Community 2665 - "Entity (Community 2665)"
Cohesion: 1.00
Nodes (3): TierType.cs, Perpetuum.ExportedTypes, TierType.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, ExtensionGive(), if()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, if(), OneLocationTest()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, GangInviteReply(), if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, if(), MarketCancelItem()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, if(), SparkUnlock()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2410 - "Entity (Community 2410)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2409 - "Entity (Community 2409)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs, NewEntityViewModel.cs

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2694 - "Entity (Community 2694)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

