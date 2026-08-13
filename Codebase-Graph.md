# Graph Report - src  (2026-08-13)

## Summary
- 20552 nodes · 34700 edges · 2713 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `TrashItems` - 3 edges
2. `LootItemRepository` - 3 edges
3. `SetItemName` - 3 edges
4. `ILootItemRepository` - 3 edges
5. `ChangeAmmo` - 3 edges
6. `IWeatherService` - 3 edges
7. `ListContainer` - 3 edges
8. `UnstackAmount` - 3 edges
9. `RelocateItems` - 3 edges
10. `Perpetuum.RequestHandlers.Production` - 2 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, EPBonusSet(), CountOfPlayers(), SetWeather(), SetVisibility(), SetMaxSessions(), Secure(), RelayClosed() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, SetCoreRecharger(), SensorStrengthProperty(), switch(), StopMoving(), Unit(), ToDictionary() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, AddToSelectedItems(), AddToSelectedArtifacts(), AddParticipant(), AddToSelectedMinerals(), AddToSelectedLocations(), CalculateEp(), AddToSelectedTargets() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, IsRobotSelectedForCharacter(), IsInTraining(), IsPrivilegedTransactionsAllowed(), CheckPrivilegedTransactionsAndThrowIfFailed(), CheckNickAndThrowIfFailed(), CorporationWallet(), CompareTo() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, RemoveFromZone(), ReloadContainer(), ItemInfo(), IsUnitPVPAggro(), OnEnterZone(), OnDead(), OnEffectChanged() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, TryScaleByTypeOrCopyPrimaryQuantity(), TryGetResearchableItemFromResearchTarget(), TryCopyDefinitionFromPrimaryLinkedTarget(), ToDictionary(), SetSecondaryDefinitionFromMissionItemsPool(), ScanMineralRandomTarget() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, OnMemberRoleUpdated(), OnMemberRemoved(), AddMember(), CheckCeoLastActivityAndThrowIfFailed(), CanSetTaxRate(), cache_removeMember() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, Remove(), ReleaseLootContainer(), ResetOwner(), SendPacketToLooters(), SendLootListToPlayer() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, catch(), CanHandleMissionEvent(), AlarmSwitchZoneTarget(), DrillMineralZoneTarget(), CreateSubmitItemEventInfo(), DrillMineralEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, DateTime(), Area(), GenxyReader(), Dispose(), for(), ParseArea() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, GetExtensionPointsCollected(), GetExperienceBoostingFactor(), GetEpForActivityHistory(), AccountManager(), AddExtensionPointsBoostAndLog(), AccountTransactionLogEvent() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleSetPrimaryLock(), HandleRemoveLock(), HandleSetLayer(), LogoutPlayer(), HandleUseItem(), lock(), OnNext() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, DockInMissionTarget(), CreateTargetFromConfigRecord(), ArgumentOutOfRangeException(), FetchItemMissionTarget(), DrillMineralMissionTarget(), DrillMineralRandomTarget() (+37 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, LazyInitConstructionRadiusByEgg(), LazyInitBlockingRadiusByEgg(), IsUnitOrEggOwnedByCorp(), CheckWallPlantingAndThrow(), CheckSlopeInRadiusWithBeams(), DeletePBSDockingBase(), CreatePBSDockingBase() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, LookUpPrimaryDefinitionOrSelectPlantMineralDefinition(), GetSourceTargetForSecondaryDefinition(), LookUpPrimaryDefinitionOrSelectMineralDefinition(), LookUpPrimaryDefinitionOrSelectNpcDefinition(), TryScaleByTypeOrCopyPrimaryQuantity(), SelectRandomMissionStructure(), TryGetResearchableItemFromResearchTarget() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, while(), Update(), using(), IsFacilityExists(), LineQuery(), IsUpdateRunning(), RefineQuery() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, TryGetInvite(), Stop(), Start(), ScheduleIntrusionIncome(), CorporationManager(), CorporateInvites (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): Outpost.cs, SAPInfo(), SetDefenseStandingLimit(), SelectNextIntrusionStartTime(), SetSiteMessage(), UpgradeFacility(), ToDictionary(), GetOwnershipInfo() (+36 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, CreateWithRandomEID(), CancelProduction(), CalculateResultingPoints(), GetProductionLevel(), GetPointExtensionBonus(), GetMaterialExtensionBonus() (+36 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, SendTargetStatusToGangOnCommitted(), SendTargetStatusToGang(), SendTargetStatusToGangAsync(), CreateDeliveryHelper(), AdvanceTarget_SummonNPCEgg(), AdvanceTarget_Teleport(), AdvanceTarget_MineralDrilled() (+35 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, OnUnitDamageTaken(), OnSave(), OnOrphanedStateChanged(), CalculateReinforceEnd(), ActiveReinforceState(), AddToDictionary() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, TryGetMissionById(), while(), TryGetAgent(), GetTargetById(), GetTargetByStructureUnit(), GetStartItems(), catch() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_summon_npc_egg(), Visit_MissionTarget_scan_unit(), Visit_MissionTarget_submit_item(), Visit_MissionTarget_spawn_item(), Visit_MissionTarget_scan_mineral(), Visit_MissionTarget_scan_container(), Visit_MissionTarget_RND_use_itemsupply() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, AutoProcessSellorders(), AddCategoryToMarket(), AddDevItemsToMarket(), AddOtherStuffToGammaMarket(), CreateWithRandomEID(), CreateBuyOrder(), ClearVendorItems() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, GetDebugInfo(), GetBandwithLoad(), GenerateTerritoryDictionary(), SetDeconstructionRight(), SendNodeUpdate(), Save() (+30 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, Vector2(), Vector3(), GetTwentyFourNeighbours(), GetHashCode(), GetPositionTowards2D(), GetEightNeighbours(), GetAngle() (+29 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, AmmoHandlerState(), ActiveModule, ActiveState(), ForceIdleState(), Finish(), Exit() (+29 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, SetSuccessToMissionLog(), SnapPopNpcTargetsToPreviousStructures(), SpawnTargets(), AddParticipantsToInfo(), WriteSuccessLogFirstEntry(), WriteSuccessLogToSqlAllTargets(), OnMissionFailure() (+28 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): Robot.cs, VisitRobotComponents(), VisitRobotInventory(), UseItem(), ToDictionary(), UpdateVisibilityOf(), OnUpdate(), OnLockStateChanged() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, DeselectCharacter(), catch(), CreateRequest(), CreateLocalRequest(), Start(), SignIn() (+26 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, OnConnectionCreated(), IsAnyNodeOutsideOfNetworkRange(), MakeConnection(), INotifyConnectionModified, if(), GetOutConnectionsMax() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateWallPlaces(), CreateWallPossibleMap(), DrawLayers(), ZoneDrawStatMap(), switch(), SendDrawFunctionFinished(), return() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, UpdatePositionByStructureEid(), UpdatePositionById(), UpdatePosition(), ToString(), PostLoadedAsConfigTarget(), ModifyWithRecord(), Perpetuum.Services.MissionEngine.MissionTargets (+24 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, SendObjectiveCompleteMail(), SendActivationMailToOnlineCharacters(), SendIntroMail(), SendFinalStandingsMail(), ActivityTypeName(), catch() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, HelpingFor(), HasFriendsNeedingSupport(), GetSupportCandidates(), GetLockByPosition(), GetActiveHostiles(), CalculateCombatRange(), CalculateMaxCombatRange() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, ExtractCalibrationProgram(), DeleteById(), DecreaseRounds(), DeleteAllByFacilityEid(), GetOrCreateCalibrationProgram(), GetMaterialEfficiencyPercentage(), GetMaterialPoints() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, UseItem(), TryActivate(), StrongholdExitRift(), StrongholdEntryRift(), LogTransaction(), IsUsageExceeded() (+23 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, GetPublicContainer(), GetPublicContainerWithItems(), GetPublicCorporationHangarStorage(), LeaveChannel(), JoinChannel(), IsVisible() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.06
Nodes (31): Mill.cs, CalibrateLine(), CalculateFinalTimeMultiplier(), CalculateProductionPrice(), CalculateFinalProductionTimeSeconds(), LineStart(), GetTimeExtensionBonus(), GetSlotExtensionBonus() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, GetClaimedTierIds(), foreach(), GetActivityRates(), EXISTS(), GetTiers(), GetParticipantRankings(), GetSetMemberDefinitions() (+23 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): Outpost.cs, DeploySAP(), CleanUpIntrusionProductionStack(), DegradeIntrusionProductionStack(), catch(), ProductionStabilityGain(), ProcessStabilityChange(), Outpost() (+22 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, AppendUShort(), AppendPosition(), AppendUInt64Array(), AppendStream(), Skip(), ReadUtf8String(), ReadUShort() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, ProductionFacility(), Perpetuum.Services.ProductionEngine.Facilities, OnLoadFromDb(), ToString(), MoveItemsToStorage(), LoadParentEntity(), LoadIsOnTrainingZone() (+21 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, OnUpdateToDb(), OnUpdate(), OnOnlineStatusChanged(), GetDebugInfo(), GetConnectedDockingBase(), Enter() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, cast(), Get(), CreateMarketOrderFromRecord(), foreach(), Delete(), GetOrdersToCleanup() (+20 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, TransportAssignmentHistory(), SubmitTransportAssignment(), RetrieveTransportAssignment(), CharacterDeleted(), CancelWaitingTransportAssignment(), GetAssignmentCount(), Get() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, IsLocked(), GetSecondaryLocks(), if(), IsInLockingRange(), while(), LockHandler() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ScanUnitMissionTarget(), ScanMineralMissionTarget(), ScanContainerMissionTarget(), UseSwitchMissionTarget(), UseItemsupplyMissionTarget(), TeleportMissionTarget() (+20 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, IsReinforced(), Perpetuum.Zones.PBS, ModifyConstructionLevel(), IPBSCorePump, IPBSAcceptsCore, if() (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, MissionTargetAdvancedAsync(), MissionTargetAdvanceByType(), MissionTargetAdvanced(), if(), GetTargetInProgress_and_missionInProgress(), GetTargetInProgress_and_missionInProgressByTargetType() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, CanStartVote(), AddRecruitedMember(), CanDeleteVote(), CanSetVoteTopic(), GetVoteEntries(), GetOrThrow(), GetVote() (+19 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, ZoneSession(), WriteFQLog(), WriteLocalChatLog(), WritePacketLog(), HandleAuth(), catch(), Disconnect() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, OnInsertToDb(), OnDeviceCreated(), OnEnterZone(), UpdatePlayerVisibility(), return(), SendUpdateToAllPossibleMembers(), ToDictionary() (+19 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, CreateWithRandomEID(), CancelProduction(), CalculatePrototypeTimeSeconds(), RealMaxSlotsPerCharacter(), RemoveStorage(), Prototyper (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, GetBulletinList(), foreach(), GetBulletinEntries(), GetBulletin(), if(), GetEntryOwner() (+18 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.08
Nodes (26): Character.cs, GetPlayerRobotFromZone(), GetExtensionBonusWithPrerequiredExtensions(), GetExtensions(), GetExtensionsBonusSummary(), WriteValueToDb(), SetExtensions(), if() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, CreateChannel(), Announcement(), PinnedAnnouncement(), OnSessionAdded(), Perpetuum.Services.Channels, DiscordPinnableMessage(), GetAllChannels() (+18 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): Zone.cs, Zone(), Stop(), ToString(), Update(), GetSessionByCharacter(), GetPlayer(), Enter() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, GenxyConverter(), Deserialize(), HasValue(), ConvertGenxyString(), ConvertIntList(), ConvertExpandoObject(), ConvertDecimal() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.08
Nodes (26): Container.cs, RemoveChild(), RemoveItemByDefinition(), RebuildTree(), GetAndRemoveItemByDefinition(), CheckAccessAndThrowIfFailed(), for(), IsLogSkipped() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, if(), GetViewerByDocumentId(), GetSingleDocumentFromSql(), GetRegisteredCharactersFromDocument(), GetMyDocumentsToDictionary(), GetDocumentConfig() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (25): SAP.cs, RemovePlayerInfo(), SendSapInfoPacketToPlayers(), SAP(), OnUpdate(), IntrusionCorporationScore(), IsHostileFor(), GetPlayerInfo() (+17 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): Entity.cs, SetMaxHealth(), RemoveChild(), RebuildTree(), Save(), AcceptVisitor(), AddChild(), IsCategory() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, SendProductionEventToCorporationMembers(), PerpetuumException(), Perpetuum.Services.ProductionEngine, return(), WriteLog(), ToString(), SetPause() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, OnAggro(), if(), HandleBossOutpostDeath(), NpcBossInfo(), OnSafeDespawn(), OnDeAggro() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, Log(), if(), GetDefinitionFromMissionItemsPool(), GetCalibrationProgramFromPool(), CopyZoneInfo(), ScaleMineralAmount(), PerpetuumException() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, ApplyTimeText(), AddObjectiveRow(), AddLeaderboardRow(), AddTierRow(), RawSqlChange(), OnStartTimeTextChanged(), OnStartTimeChanged() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, IndustrialAI(), foreach(), GetValidLocks(), if(), Enter(), BuildPath() (+16 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, TakeOver(), ToDictionary(), SetPBSObjectHelper(), SendNodeUpdate(), SaveHelpersToDb(), SetOnlineStatus() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, GetNewArea(), FullMapScan(), Factory(), GetInfoDictionary(), Update(), Stop() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, RemoveLeaderboardReward(), QueueSaveLeaderboardReward(), QueueSaveObjective(), QueueSaveTier(), AddObjective(), AddLeaderboardReward(), Activate() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, GetBonusMultiplierForMissionStart(), FindMissionInProgressByMissionId(), FindMissionInProgressByMissionGuid(), for(), RemoveMissionInProgress(), Perpetuum.Services.MissionEngine.AdministratorObjects, MissionInProgressCollector() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, GetPropertyModifier(), EquipModuleOrThrow(), GetModule(), GetOrThrow(), UpdateRelatedProperties(), UpdateAllProperties(), ToDictionary() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, SpawnState(), SetSpawnDelay(), RunTask(), SpawnFlocks(), IsInRange(), if() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, Perpetuum.Zones.NpcSystem.AI, IsAttackable(), IsLockValidTarget(), IsValidAttackPosition(), TryMakeFreeLockSlotFor(), SelectPrimaryTarget(), ReturnToHomePosition() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteEntry, VoteHandler, GetVoteEntries(), EvaluateVote(), GetVote(), GetMyOpenVotes() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, InitMissions(), GetTargetsForMissionStructure(), GetTargetsByProgressUpdate(), HasAnyCachedTarget(), Perpetuum.Services.MissionEngine, MissionNew(), MissionAdvanceGroupOrder() (+15 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, GenerateMissionSpots(), FillEllipseOnPoint(), for(), foreach(), CheckConditionsAroundPosition(), CleanUpOneSpot() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, using(), PerpetuumException(), UpdateProperty(), switch(), VisitLock(), VisitTerrainLock() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, DeleteChannel(), Announcement(), CreateChannel(), GetChannelsByMember(), GetBannedCharacters(), GetChannelNameByDiscordId() (+15 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, foreach(), Dispose(), CreateUpdatePacket(), GetHashCode(), OnLayerAreaUpdated(), Notify() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, TryGetDockingBaseEidForMarketEid(), select(), Perpetuum.Services.MarketEngine, HandleGetWorldAveragePriceByTrades(), GetWorldAveragePriceByTrades(), GetTrainingMarketEid() (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): Player.cs, UpdateCombat(), UpdateVisibility(), switch(), SetCombatState(), SendError(), RemoveInvulnerableEffect(), SaveCombatLog() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, return(), Perpetuum.Zones.PBS.EffectNodes, PostCoreSubtract(), PBSEffectNode(), TryCollectCoreConsumption(), OnEnterZone(), GetDebugInfo() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, if(), GetTotalAmount(), HasValue(), GetValue(), Perpetuum.Zones.Terrains.Materials.Minerals, Update() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, InitProductionDescriptions(), GetFacility(), if(), InitLoadFacilities(), ForceEndProduction(), EndProduction(), EmptyNextRoundProduction() (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, RemoveStorage(), ResearchLab, Perpetuum.Services.ProductionEngine.Facilities, RealMaxSlotsPerCharacter(), OnDeleteFromDb(), GetSlotExtensionBonus(), MoveItemsToStorage() (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CollectHangarRentAsync(), CheckAccessAndThrowIfFailed(), catch(), CollectHangarRent(), TryFindContainerRoot(), ToDictionary(), using() (+14 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, ToDictionary(), Unequip(), switch(), Update(), LOSCheckAndCreateBeam(), Initialize(), LockChangedHandler() (+14 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, SendEmptyCorporationInsuranceList(), Perpetuum.Services.Insurance, select(), RemoveAll(), IsPrivateInsured(), InsuranceInfoRecordToDictionary(), IsItemInsuredByCharacter() (+14 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, GetRandomIslandPosition(), GetRandomPassablePosition(), Perpetuum.Zones.Terrains, GetPlantPositionsInArea(), DamageToPlant(), BuildLayerUpdatePacket(), areaAction() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, ChechBranchingMissionTargets(), InitPossibleMinerals(), InitMissionResolveInfos(), MissionDataCache(), InitMissionConstants(), foreach(), CollectRandomMissionsByLocation() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.19
Nodes (21): NewRobotDialog.xaml.cs, NewRobotDialog.xaml.cs, PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickAttributeChassis_Click(), NewRobotDialog(), InitializeComponent(), Perpetuum.AdminTool.Views (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, if(), GetOrAddBonusCollector(), GetOrCreateMissionInProgressCollector(), HasCharacterRunningMissions(), AddNewMissionInProgress(), AddMissionInProgress(), UpdateExpiredBonus() (+13 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, AddDirectThreat(), TryGetConstructionRadius(), Perpetuum.Units, SendPacketToWitnessPlayers(), SpreadAssistThreatToNpcs(), GetConstructionRadius(), AddThreat() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, EconomyMarketHealthRepository(), EconomyRepository(), EconomyMoneySupplyRepository(), EconomyInsuranceRepository(), Perpetuum.AdminTool.ViewModels, OnCurrentModeChanged(), OpenSettings() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, if(), return(), var(), Perpetuum.AdminTool.Export, foreach(), AddTiersAsync() (+13 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, IAccountManager, GetLockedEpByAccount(), GetTransactionHistory(), GetWallet(), Perpetuum.Accounting, LogTransaction() (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, return(), Perpetuum.Zones.PBS, VisitActiveState(), Update(), VisitWarmUpState(), WarmUpRawCoreState(), WarmUpCoreUserNodeState() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, DropLootToZone(), AddToDictionary(), ConstructionLevelChange(), IsConstructionUp(), GetUpdateDictionary(), Factory(), Init() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): Item.cs, UnstackAll(), return(), ToDictionary(), StackToOrThrow(), while(), Initialize(), OnPropertyChanged() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_research(), Visit_MissionTarget_RND_submit_item(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_lock_unit() (+13 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, ResetLocks(), Perpetuum.Robots, SubscribeLockEvents(), SetPrimaryLock(), IsInLockingRange(), GetSecondaryLocks() (+12 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, GetContainer(), CashInOnSubmit(), Expired(), PayOutReward(), InsertToDb(), PayCollateralToPrincipal(), GiveUpAssignment() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, ToGuardCombatDroneAI(), ReturnToHomePosition(), ToAttackCombatDroneAI(), ToEscortCombatDroneAI(), SelectPrimaryTarget(), return(), IsAttackable() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, GetStandingData(), FindMissionOwnerByGuid(), ForEachTargetDoSomethingByType(), GenerateMissionAtLocationReport(), ReadMissionInProgressByGuid(), PlaceRandomPoint(), UpdateMissionStructure() (+12 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.10
Nodes (20): Channel.cs, foreach(), CheckRoleAndThrowIfFailed(), CreateNotificationMessage(), Equals(), SendAddMemberToAll(), Perpetuum.Services.Channels, IsOnline() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, ToDictionary(), SetOnlineStatus(), SendNodeUpdate(), TakeOver(), LockHostile(), GetDebugInfo(), GetCoreMinimumFromModules() (+12 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, GetMembers(), Gang(), GetGangData(), Factory(), ToDictionary(), ToString() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, Perpetuum.Zones.Terrains, GetPlantTypeCountFromRange(), IsCloserThan(), GrowPlantOnTile(), ProcessAll(), return(), action() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, SendToCharacter(), SendByCorporationRole(), SendToAccount(), SendToAll(), if(), foreach() (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, DoHarvesting(), foreach(), GenerateHeat(), HarvesterModule(), Perpetuum.Modules, if() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, Update(), while(), UseRemoteChannel(), BandwidthHandler(), AddDebugInfoToDictionary(), GetRemoteChannelByUnit() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, LoadDefaultMarketsToDictionary(), if(), GetMarketOrdersCount(), CheckSellOrderCounts(), CreatePlasmaBuyOrdersOnExistingGammaBases(), foreach() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, WritePBSLog(), InsertPBSLog(), GetCapsuleDefinitionByPBSObjectDefinition(), HandleDockingBaseDead(), if(), while(), PushPlayersFromPosition() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, AcceptVisitor(), IsGoodHighwayTarget(), GetConnectedHighwayTargets(), GetOutgoingLiveSegments(), GetDebugInfo(), TryCollectCoreConsumption(), return() (+11 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, PutLoots(), PinCodePacketBuilder(), CanRemoveIfEmpty(), Build(), AddLoot() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): Mission.cs, RandomMission(), ToDictionary(), ToString(), Perpetuum.Services.MissionEngine.Missions, CheckRequiredStandingsToOtherAlliances(), CheckConsistency(), CheckPeriodicMissions() (+11 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, using(), SendClientMessageOnComplete(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), EquipChange(), GetContainer() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, Unpack(), Repair(), SendErrorMessageToOwner(), StackMany(), using(), Pack() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, SteamEncryptedAppTicket_BDecryptTicket(), SteamEncryptedAppTicket_BIsTicketForApp(), SteamEncryptedAppTicket_BUserIsVacBanned(), Perpetuum.Services.Steam, UnixTimeStampToDateTime(), SteamEncryptedAppTicket_GetTicketSteamID() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, while(), UnregisterMapping(), UpnpNatDevice(), Touch(), catch(), GetGenericMappingAsync() (+11 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, AddParticipants(), AddParticipant(), WithOutpost(), StabilityAffectBuilder(), Perpetuum.Services.EventServices.EventMessages, StabilityAffectingEvent (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, SpawnNpcOnSuccess(), DropLootFromSecondaryDefinition(), AttachToNpc(), CanHandleMissionEvent(), AddToDictionary(), AddDirectPresenceToPosition(), Perpetuum.Services.MissionEngine.MissionTargets (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, SetGroundType(), PlantInfo, return(), Perpetuum.Zones.Terrains.Materials.Plants, Equals(), Check() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, OnPlayerAddToZone(), OnPlayerEnterZone(), OnPlayerExitZone(), Perpetuum.Services.Strongholds, IsSameZone(), ApplyDespawn() (+10 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, ToCharacter(), SetExtraInfo(), ToAll(), ToAccount(), Build(), WrapToResult(), FromRequest() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Delete(), Add(), Get(), GetByDefinition(), GetAll() (+10 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzoneGroup(), IsSpawned(), OnPresenceExpired(), foreach(), AddConfigs() (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, ToFixedFloat(), ToBool(), ToByte(), SplitIntoChunks(), Max(), LinearInterpolate(), LimitWithFalloff() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, ToString(), ReadAllLines(), ReadAllBytes(), ReadAllText(), Exists(), CreateDirectory() (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, while(), VarName(), Perpetuum.AdminTool.Export, AddAggregateValuesAsync(), AddComponentsAsync(), AddBeamAssignmentAsync() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, BaseAI(), Exit(), Enter(), ToGatheringIndustrialDroneAI(), RunModules(), ToAggressorAI() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, OnNodeDecrease(), MineralNode(), OnNodeUpdated(), OnNodeExpired(), for(), GetNearestNode(), CreateNode() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, OnCloneChassisChanged(), OnCloneHeadChanged(), OnCloneInventoryChanged(), NewRobotDialogViewModel(), LoadCloneAsync(), Cancel(), InitializeAsync() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.11
Nodes (18): Npc.cs, using(), UpdateUnitVisibility(), UpdateVisibility(), Tag(), AcceptVisitor(), Perpetuum.Zones.NpcSystem, OnEnterZone() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, UpdateState(), switch(), WriteNPCStateAnnouncerLog(), IsUpdatable(), SapStateAnnouncer(), Perpetuum.Services.EventServices.EventProcessors (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, DecreaseBonus(), AdvanceBonus(), Timeout(), ToString(), ToDictionary(), SaveToDb() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, TryReApplyDespawnEffect(), ToString(), Perpetuum.Units, RemoveDespawnEffect(), IUnitDespawnHelper, HasEffectOrPending() (+10 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, OnPathFinderDebug(), Perpetuum.PathFinders, ToString(), while(), FindPath(), AStarLimited() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, LoadByOwner(), IEntityRepository, Insert(), Load(), Delete(), GetName() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, InitBandwidthHandler(), HasFreeBandwidthFor(), GetSpawnPosition(), if(), SyncRemoteChannels(), Perpetuum.Modules (+9 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, HtmlElementAttributesAttribute(), ContractAnnotationAttribute(), HtmlAttributeValueAttribute(), BaseTypeRequiredAttribute(), Perpetuum, MeansImplicitUseAttribute() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, TranslatedName(), TryAddNew(), OpenNewItemDialogAsync(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, OpenNewRobotDialogAsync(), EntitiesViewModel() (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnUpdate(), OnWarmUpCycle(), ToActiveState(), PostCoreSubtract(), ToWarmUpState(), WarmUpCycleWork(), WriteLog() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, LoadFacilityEidsFromActiveZones(), Perpetuum.Services.ProductionEngine, LoadAllLiveFacilityEids(), LoadStorageEid(), InsertComponentToSql(), FindResearchKitDefinitionByLevel(), GetComponentAmountFromSql() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.12
Nodes (17): Market.cs, using(), SeasonActivityEvent(), RecordWeeklyRawMatPurchase(), MarketTaxHelper(), Market(), PayOutToSeller(), if() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, GetAdditiveComponent(), foreach(), catch(), return(), if(), Perpetuum.Services.ProductionEngine.Facilities (+9 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, Update(), IsEmpty(), LootItemRepository, LootItem(), CreateLootItemFromRecord() (+9 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, while(), for(), CalculateBufferOffset(), CheckOneTileForSlope(), CalculateSlopeByAltitude(), TerraformingOperationVisitor, Perpetuum.Zones.Terrains.Terraforming.Operations (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, ScoreCandidate(), IsValidSupportPosition(), Perpetuum.Zones.NpcSystem.AI, RunModules(), Exit(), Enter(), HasLineOfSight() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): Container.cs, using(), return(), RemoveItem(), RelocateItems(), RemoveItemOrThrow(), ReloadItems(), GetItems() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, VisitRandomMission(), SelectRewards(), Perpetuum.Services.MissionEngine.Missions, VisitMission(), MissionRewardItemSelector(), if() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, LogRandomItemCreated(), LogActivation(), if(), LogOpen(), HandleEPBoost(), HandleCalibrationTemplateItem() (+9 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_find_artifact(), Visit_MissionStructureTarget(), Visit_MissionTarget_RND_drill_mineral(), Visit_MissionTarget_RND_fetch_item(), Init(), GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_research() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, CheckState(), CheckMessage(), CheckReinforcements(), ExpireWave(), foreach(), ComputeFieldPercentConsumed() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, GetAssignmentInfo(), ClearAssignmentId(), CheckSubmitConditionsAndThrowIfFailed(), AddItem(), AcceptVisitor(), ToDictionary(), SetRandomName() (+8 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, switch(), SetFindRadius(), Save(), SetSelectableSpotAmount(), Perpetuum.Services.MissionEngine, Init(), GetTerminalSpotsFromZone() (+8 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, ServerAddsParticipant(), Start(), Update(), RunningMissionList(), NpcPresenceExpired(), SendRunningMissionList() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, WriteLog(), if(), GetTargetUnits(), Exit(), Enter(), Update() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnUpdate(), OnBeforeRemovedFromZone(), IsHostileFor(), IsHostile(), OnUnitLockStateChanged(), if() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, ValidatePlants(), SpawnPlants(), RenewMaterial(), SetBlockInfo(), SetPlantInfo(), ValidateTile(), ForEachInCube() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootService, Perpetuum.Services.Looting, LootGeneratorItemInfo(), if(), GetIntrusionLootInfos(), GetFlockLootInfos() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, HasFlag(), ContainsIgnoreCase(), Delay(), GetXmlElementText(), string(), ToPrintableXml(), WhenAny() (+8 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, Cancel(), PayBackBuyOrder(), IsModifyTimeValid(), MarketOrder(), IsAffectsAverage(), ToString() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, CreateAltitudeBitmap(), RegisterCreator(), GenerateNewFlagsMap(), if(), foreach(), DrawStringTopLeft(), DrawNpcPresencesOnGraphic() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, CalculateEp(), AcceptVisitor(), AddProperty(), UpdateProperty(), OnGathererMaterial(), switch(), Perpetuum.Modules (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, return(), NextString(), Perpetuum, NextTimeSpan(), NextLong(), NextInt() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, foreach(), DoGetRelicListDictionary(), for(), FindRelicPosition(), Perpetuum.Services.Relics.RelicManagers, GetNextRelicType() (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, DrillMineralEventInfo(), CreateBeam(), CheckEnablerEffect(), DoExtractMinerals(), OnGathererMaterial(), foreach() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, AppendAllLines(), GetFiles(), CreatePath(), Exists(), CreateDirectory(), ReadAllLines() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, PlayerTimeout(), if(), GetHashCode(), Perpetuum.Zones, foreach(), Equals() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetDamaged(), SetHealth(), SetQuantity(), AsRepackaged(), AsDamaged() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, UpdateValidUntil(), UpdateOwnerToSql(), WriteBody(), SetBody(), Perpetuum.Groups.Corporations, ReadBody(), Rent() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, UpdateVisibility(), SentryTurret(), UpdateUnitVisibility(), OnUpdate(), Kill(), OnAggression() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnFlockRemoved(), OnPresenceExpired(), OnUpdate(), OnFlockAdded(), ExpiringPresence() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): Flock.cs, Update(), ToDictionary(), SpawnAllMembers(), switch(), SpawnOriginSelector(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition() (+8 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, MatchesFilter(), catch(), FlocksViewModel(), SuggestNextPresenceId(), ResolveEntityName(), ResolvePresenceName(), SaveAll() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, OnEnterZone(), SetDespawnTime(), OnUpdate(), Perpetuum.Zones.FieldEffectGenerators, if(), GetTargetsByPosition() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, for(), Any(), Perpetuum.Zones.Terrains, LayerTypeFlags(), HasFlag(), if() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, GetFacilityAndCheckDocking(), AddPBSBase(), Update(), Start(), Stop(), return() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): Gate.cs, ToDictionary(), Rename(), Save(), PerpetuumException(), Perpetuum.Zones.Gates, IsVisible(), OnRemovedFromZone() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), LoadAsync(), OnIsRecalculatingChanged(), OnIsLoadingChanged(), UpdateSinkWarning() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, foreach(), for(), OnUpdate(), OnFlockAdded(), LoadFlocks(), OnFlockAllMembersDead() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, GetSlopeFromBuffer(), HandleRequest(), foreach(), HandleRequest_real(), for(), AreaTestProgramCodeSourceMethod(), CheckOneTileBySlope() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, RemoveDefaultUnit(), IZoneUnitService, GetAll(), Perpetuum.Zones.ZoneEntityRepositories, if(), AddUnit() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadTop10LeaderboardAsync(), LoadTiersAsync(), LoadTodaysDailyObjectivesAsync(), LoadTierDistributionAsync(), LoadObjectivesAsync(), LoadObjectiveCompletionAsync(), LoadLeaderboardRewardsAsync() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, GetActiveReinforcments(), foreach(), FindSpawnPosition(), ExpireWave(), CleanupAllAttackers(), GetHomePos() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, UpdatePlayerVisibility(), Perpetuum.Services.Relics, RemoveFromZone(), ToDebugDictionary(), OnRemovedFromZone(), IsAlive(), Init() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, Perpetuum.Zones.Effects, GetEffectsByCategory(), GetEffectByToken(), GetEffectsByType(), RemoveEffectByToken(), ProcessNewEffects(), RemoveEffectsByType() (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, EntityRepository(), if(), foreach(), BuildTreeFromList(), Delete(), while() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, Perpetuum.AdminTool.ViewModels, OnIsLoadingChanged(), OnSelectedRowChanged(), OnFilterTextChanged(), RobotTemplatesViewModel(), TryAddNew(), Save() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WritePosition(), WriteFloatBytes(), WriteLong(), WriteInteger(), WriteEscapedString(), WriteToken(), WriteString() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, TryGet(), LoadDefinitionConfigs(), LoadAll(), Perpetuum.EntityFramework, GetEnablerAndRequiredExtensions(), Get() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, SetDespawnTime(), Perpetuum.Zones.Teleporting, SetCooldownInterval(), OnUpdate(), MobileTeleport(), GetTeleportDescriptions() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, Perpetuum.Modules, UpdateProperty(), switch(), OnAction(), if(), ConsumeAmmo() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, while(), OnValidateClick(), RobotTemplatesView(), Perpetuum.AdminTool.Views, OnSaveClick(), OnReloadClick() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, DeleteAndInform(), CreateSparkTeleport(), DeleteAllSparkTeleports(), SparkTeleportHelper(), GetSparkTeleportDescriptionInfos(), Perpetuum.Services.Sparks.Teleports (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, sizeof(), PutInt(), Reset(), Send(), Perpetuum.Zones, AppendInt() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, WithDurationModifier(), SetType(), WithCorePerTick(), WithCorporationEid(), SetSource(), Perpetuum.Zones.Effects, SetOwnerToSource() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, Perpetuum.Services.Weather, if(), GetRandomWeather(), OnSubscribe(), GetCurrentWeather(), for() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), ThrowIfTrue(), ThrowIfNotNull(), ThrowIfFalse(), ThrowIfNullOrEmpty(), return() (+7 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, for(), Abbreviate(), BuildTopicFromState(), BuildChatAnnouncement(), GetStateMessage(), foreach(), GetNpcName() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, Start(), Update(), Stop(), Perpetuum.Services.Relics, IsSpawnTooClose(), MakeRelic(), IsValidPos() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, UnlockedSpark(), ResetSparks(), switch(), SendSparksList(), Perpetuum.Services.Sparks, GetUnlockedSpark(), IsSparkUnlocked() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, return(), Perpetuum, RemoveSpecialCharacters(), RemoveComment(), IsIPv4(), if() (+7 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildDeleteTier(), BuildActivate(), BuildDeleteObjective(), BuildDeactivate(), Perpetuum.AdminTool.Seasons, BuildUpdateObjective(), BuildUpsertActivityRate() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, while(), MissionResolveTester(), RunTestParallel(), Perpetuum.Services.MissionEngine, InsertChunk(), foreach() (+7 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, AddMember(), DeleteSet(), CreateSet(), AddThreshold(), ReloadAsync(), OnThresholdPropertyChanged(), OnSelectedSetChanged() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, UseTimeout(), SetActive(), if(), Perpetuum.Zones.Teleporting, SelectTypeByZones(), Factory(), SetTargetRange() (+6 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, FindScreenPath(), Exit(), FindNewCoverPositionAsync(), FindCoverPosition(), Enter(), ToAggressorAI(), IsValidCoverPosition() (+6 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, SetRole(), RemoveMember(), JoinMember(), PerpetuumException(), Perpetuum.Groups.Gangs, OnGangMemberRemoved() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Insert(), if(), GravelRepository(), GravelLayer(), GravelConfiguration(), foreach() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone(), OnZoneEffectAdded(), InitCollection(), OnZoneEffectRemoved(), ZoneEffectHandler() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, MatchesFilter(), catch(), TryAddNew(), RobotTemplateRelationsViewModel(), SaveAll(), ResolveTemplateName(), ResolveEntityName() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), ToDictionary(), Perpetuum.Units.FieldTerminals, GetPublicContainer(), if(), OnRemovedFromZone() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.14
Nodes (14): Egg.cs, StartProgressBar(), Perpetuum.Zones.Eggs, RemoveFromZone(), SendBeamToPlayer(), RemoveSummoner(), OnUpdate(), EndProgressBar() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, CreateStandingInfoFromRecord(), Delete(), foreach(), GetStandingForCharacter(), GetStandingLogs(), InsertOrUpdate() (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, foreach(), OnRemoveSelectedClick(), OnDataContextChanged(), OnReloadClick(), OnLanguagesChanged(), OnAddLanguageClick(), TranslationsView() (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, TrySerialize(), ToInt(), while(), SerializeSlots(), OnLegDefinitionChanged(), RobotTemplateEditorViewModel(), ReadModules() (+6 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.14
Nodes (14): Area.cs, GetRandomPosition(), GetHashCode(), GetOffset(), GetPositions(), FromRectangle(), ForEachXY(), AddBorder() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, GetPublicCorporationHangarStorage(), GetMarket(), GetItemShop(), GetProductionFacilities(), GetPublicContainer(), GetTrainingDockingBase(), LoadUnit() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, CalculateVolume(), Exists(), GetByEid(), Get(), EntityDefault(), TryGet() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, SpreadDecorDelete(), UpdateDecorSql(), SpreadDecorChanges(), SampleDecorEnvironment(), DrawDecorEnvironment(), IDecorHandler (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, KeepOutDist(), MineralNodeGeneratorBase(), NormalizeNoise(), IsValid(), IsKeepOutMaterial(), Generate() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, InsertOrThrow(), values(), Perpetuum.Zones.Scanning.Results, MoveToFolderById(), MineralScanResultRepository(), GetAll() (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, if(), RelicSpawnInfo(), Perpetuum.Services.Relics, HasPosition(), Position(), GetRate() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, GetFlocksForPresenceLevel(), EscalationInfo, foreach(), GetByPresence(), EscalatingPresenceFlockSelector(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, RelicInfo(), SetPosition(), ToDictionary(), GetFaction(), GetPosition(), GetID() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, OnPathFinderDebug(), FindPathAsync(), FindPath(), GetHashCode(), RegisterDebugHandler(), PathFinderNodePassableHandler() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Insert(), HasMembers(), GetAllChannelNamesByCharacter(), if(), GetAllByCharacter(), ChannelMember() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, GetReputationFor(), AddMany(), CreateStandingsHolder(), Remove(), GetStandingsList(), Init(), ReloadStandingForCharacter() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, SeasonRepository(), using(), if(), WITH(), while(), VALUES(), TierDistributionRow() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, if(), for(), foreach(), GrowingPresence(), CreateAndAddFlock(), LoadFlocks() (+6 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, SeasonStatus(), SeasonDeactivate(), SeasonRedeliverLeaderboard(), SeasonInfo(), SeasonForceEnd(), SeasonAddTier(), SeasonActivate() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, OnUpdate(), SpawnFlock(), Perpetuum.Zones.NpcSystem.Presences, CreatePortalState(), CreateDelayState(), if() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, if(), GetByCorporation(), GetOrThrow(), GetCharacterMembers(), DefaultAlliance, return() (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, PerpetuumException(), TerraformMultiModule(), switch(), SimpleTileTerraformingOperation(), GetTerraformingOperation(), OnAction() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, Perpetuum.Groups.Corporations, GetDockingBaseEid(), IsFreelancerCorporation(), if(), GetFreelancerCorporation(), switch() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, Enter(), ActiveWork(), EnergyStateFactory(), ApplyCurrentEffect(), ActiveEnergyState(), WarmUpEnergyState(), SaveToDb() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, UpdateAllProperties(), WeaponAmmo, UpdateCleanDamages(), Perpetuum.Modules.Weapons, Initialize(), GetCleanDamages() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, Perpetuum.AdminTool.ViewModels, NpcLootViewModel(), OnFilterTextChanged(), OnSelectedRowChanged(), OnRowPropertyChanged(), MatchesFilter(), catch() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, LoadRedeemableItemById(), ListGoodiePacks(), GetMyRedeemableItems(), GetGoodiePacks(), GetNonRedeemedCampaignIds(), RedeemableItem(), ToDictionary() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.15
Nodes (13): PerpetuumBootstrapper.cs, WaitForStop(), TerrainFactory(), using(), switch(), TryInitUpnp(), Perpetuum.Bootstrapper, Start() (+5 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, foreach(), for(), CreateBeams(), CreateSingleBeamToPositions(), CreateDebugBeam(), CreateBeam() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, catch(), SwitchZoneDegrade(), SendMessageToAll(), ZoneSetTilesControl(), using(), if(), CheckZoneId() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, OnPresenceExpired(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, NpcSpawnEventHandler(), catch(), CheckState(), CheckMessage(), GetNextWave() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, Shutdown(), SendStateToAll(), SendToAll(), Perpetuum.Host, if(), CancelShutdown() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, Receive(), if(), foreach(), RaiseDeviceFound(), Open.Nat.Discovery, while() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): Area.cs, for(), Distance(), Equals(), Contains(), Clamp(), if(), Slice() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, while(), UpdateOrDeleteItem(), PlayerItemProgress, SubmitItem(), UpdateProgess(), IsInRangeOf3D(), AppendTopScoresToPacket() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, SetLoots(), Perpetuum.Services.Relics, SetAlive(), RemoveFromZone(), PopRelic(), GetPosition() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, DiscoverDevicesAsync(), DiscoverDeviceAsync(), DiscoverAsync(), RenewMappings(), ReleaseAll(), NatDeviceNotFoundException() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, FindPassablePointInRadius(), CheckLinearPath(), DoAoeDamage(), DoAoeDamageAsync(), ToWorldPosition(), IsTerrainConditionsMatchInRange(), ILayerFileIO (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, ProcessLayerActions(), lock(), catch(), if(), Perpetuum.Zones.Terrains.Materials.Minerals, while() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, Perpetuum.AdminTool.ViewModels, OnCloneSourceChanged(), SeedTranslations(), SaveAsync(), Cancel(), BuildSummary(), nameof() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, GetFirstLevelChildrenByCategoryflags(), CreateEntityFromRecord(), GetChildrenCount(), GetChildByDefinition(), LoadTree(), LoadByOwner(), LoadRawTree() (+5 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, WriteToOutbox(), if(), DeleteMail(), catch(), foreach(), WriteMailToTargets() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadAgeBucketsAsync(), EconomyMarketHealthRepository(), if(), LoadVelocityAsync(), Perpetuum.AdminTool.Economy, LoadBasketAsync() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ScaleComponents(), GetRequiredComponentsInfo(), GetPrototypeDefinition(), ProcessComponentRequirement(), Perpetuum.Services.ProductionEngine, Factory(), ToDictionary() (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, Factory(), DoTeleport(), CreateRewardItems(), CharacterWizardInfo(), switch(), HardcodedLookUp() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, switch(), LoadGatherBreakdownAsync(), LoadConfigAsync(), LoadCoveredMaterialsAsync(), LoadDerivedMaterialsAsync(), foreach(), Perpetuum.AdminTool.AutoMarket (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, OnProcessOutputRawData(), fixed(), OnProcessOutputPacketData(), OnDisconnected(), IsConnected(), switch(), Perpetuum.Network (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, TerrainUpdateNotifier(), Update(), UpdateGrid(), UpdateHolderCell(), if(), ForceUpdateGrids() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, DeletePackage(), AddItem(), BuildEnglishNameMap(), PackagesViewModel(), NewPackage(), OnSelectedPackageChanged(), OnFilterTextChanged() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Update(), DecompressNodeValues(), CompressNodeValues(), GetAll(), NullMineralNodeRepository (+5 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.29
Nodes (13): NewItemDialog.xaml.cs, NewItemDialog.xaml.cs, PickPrototypeCategory_Click(), PickCategoryMain_Click(), PickCalibrationCategory_Click(), PickPrototypeAttribute_Click(), PickCalibrationAttribute_Click(), Perpetuum.AdminTool.Views (+5 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, SmartCreature(), return(), UpdatePseudoThreats(), RemovePseudoThreat(), RecalculateMaxCombatRange(), if(), foreach() (+5 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SpreadDecorChanges(), InsertDecorSql(), Perpetuum.Zones.Decors, SampleDecorEnvironment(), Initialize(), UpdateDecorSql(), DrawDecorEnvironment() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, NofRunningMissions(), GetMissionsInProgress(), IsMissionCurrentlyRunning(), MissionInProgressCollector, AnyMissionOfCategotryRunning(), Reset() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, RefreshAsync(), RemoveBasketItem(), Perpetuum.AdminTool.ViewModels, QueueSaveBasketItem(), foreach(), CanRefresh() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, Observable, Create(), foreach(), if(), Subscribe(), OnSubscribe() (+5 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, RemoveAllOverheatEffects(), ProcessOverheat(), switch(), Perpetuum.Robots, Increase(), OverheatHandler() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.15
Nodes (13): Position.cs, while(), GetRandomPositionInRange2D(), DirectionTo(), Equals(), for(), Position(), if() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, GetZ(), CreateArea(), GetPosition(), GetPassablePositionFromDb(), FixZ(), SaveLayers() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, Perpetuum.Modules.RemoteControl, RemoteCommandTranslatorModule(), OnStateChanged(), SetupEffect(), OnAction(), foreach() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), OnSelectedRowChanged(), OnFilterTextChanged(), OnRowPropertyChanged(), SaveAll(), PresencesViewModel() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, CheckFieldTerminalRange(), CheckActiveModules(), CheckCombatState(), CheckContainerType(), while(), InRange() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetTargetFromConfig(), OnInsertToDb(), ToDictionary(), LookUpTargetFromConfig() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, GeoScannerModule(), if(), OnAction(), ConsumeAmmo(), MiningProbeAccuracy(), UpdateProperty() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, CategoryFlagsExtensions(), IsUniqueCategoryFlags(), IsAny(), GetCategoryFlagsMask(), IsCategory(), IsCategoryExists() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.15
Nodes (13): SessionManager.cs, switch(), Start(), Remove(), using(), OnSessionRsaKeyReceived(), Get(), IsOnline() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, return(), switch(), GetAllRoles(), GetAllianceEidByFractionString(), if(), IsAnyRole() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, Update(), Perpetuum.Services.MissionEngine, switch(), Start(), if(), Factory() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, LoadAll(), Perpetuum.Groups.Corporations, LoadCorporationInfo(), LoadAllianceRaces(), GetPureCorporationFromAllianceByPostFix(), GetCorporationName(), GetByAlliance() (+5 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), OnUpdate(), UpdateUnitVisibility(), OnAggression(), Perpetuum.Zones.RemoteControl, OnUnitLockStateChanged(), IsHostilePlayer() (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, GetTeleportColumns(), GetBuildingsDictionaryForCharacter(), GetStaticUnits(), UpdateUnitRelations(), IsUnitWithCategoryInRange(), IsAnyConstructibleWithinRadius2D(), GetUnitsWithinRange2D() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, SetRole(), RemoveMember(), JoinMember(), GetGangByMember(), Perpetuum.Groups.Gangs, IGangManager (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfo, Perpetuum.Services.Relay, SaveServerInfoToDb(), PostCurrentServerInfoToWebService(), Serialize(), if() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, HasFlag(), AppendToPacket(), UnitStates(), Unit, Perpetuum.Units, ToString() (+4 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, ToString(), FromRecord(), CheckStanding(), ToDictionary(), MissionReward(), Perpetuum.Services.MissionEngine.Missions (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetStepper(), default(), Contains(), DataRecordStepper(), ToInsertString(), IsDBNull(), Perpetuum.Data (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, Update(), foreach(), CheckTimer(), FindSpawnPosition(), SpawnNextWave(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, SetSpawnDelay() (+4 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, foreach(), GetUnitsWithinRange2D(), GetVisibility(), UpdateVisibility(), IsVisible(), UpdatePlayerVisibility(), Perpetuum.Units (+4 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), FindNextRoamingPosition(), Distance(), CompareTo(), CalculateCost(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindSpawnPosition() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, DockingBaseMapVisibility(), AddToDictionary(), Perpetuum.Zones.PBS, NetworkMapVisibility(), OnSave(), PBSTerritorialVisibilityHelper() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), GetFacilityInfo(), GetAdditiveComponent(), Refinery, Perpetuum.Services.ProductionEngine.Facilities, RefineQuery() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.17
Nodes (12): Damage.cs, IDamageBuilder, DamageInfo(), Perpetuum.Modules.Weapons, WithAllDamageTypes(), foreach(), Damage(), Build() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, CorporationHangarRentInfo, AcceptVisitor(), AddItem(), ToDictionary(), PerpetuumException(), GetCorporationHangarRentInfo() (+4 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, WallHealer, Perpetuum.Zones.PlantTools, Kill(), OnUpdate(), OnEnterZone(), IsMedicineLeft(), GetWallHealerCycleTime() (+4 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByMissionLevel(), FilterByRaceID(), Perpetuum.Items.Templates, if(), GetRelatedTemplate(), GetRelatedTemplateOrDefault() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, Perpetuum.Zones.PBS, OnEnterZone(), OnRemovedFromZone(), OnSummonSuccess(), OnDead(), catch(), CheckDefinitionRelatedConditionsOrThrow() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, HandleRequest(), CheckPvpState(), if(), CheckFieldTerminalRange() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, FloodFill(), DirectionTo(), Distance(), return(), IsInRange(), OffsetInDirection(), Perpetuum (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, AddItemInfo(), AddEntityInfo(), if(), HandleRequest(), InfoBuilder(), GetEntityDefaults() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, UpdateWeightToSql(), ToString(), Perpetuum.Zones.PBS.Connections, ToDictionary(), return(), InsertToDb(), GetAsUnit() (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, Build(), IBeamBuilder, Beam(), Perpetuum.Zones.Beams, WithVisibility(), WithSource(), WithType() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, using(), SendWelcomeMailBeginTutorial(), NewMailCount(), Perpetuum.Services.Mail, MoveToFolder(), OpenMail(), DeleteFolder() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshakeAsync(), SendAsync(), Send(), SendHandshake(), OnReceived(), Perpetuum.Network (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, Update(), IsInAlarmSwitchRange(), GetUseResult(), OnUpdate(), Perpetuum.Services.MissionEngine.MissionStructures, CreateInteractionBeam(), AcceptVisitor() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, Clear(), AddOrUpdateIndustrialTargetWithValue(), Remove(), GetMostValuableTarget(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueManager (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, return(), GetMaximumProbeAmount(), GetProximityProbeEids(), Perpetuum.Groups.Corporations, GetOrThrow(), GetLandMineEids() (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, ToDictionary(), Init(), MissionAgent(), Perpetuum.Services.MissionEngine.Missions, if(), FromRecord() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, UpdateIfRelated(), IsRelated(), AddToDictionary(), foreach(), AppendToPacket(), ToPropertyModifier(), ToDebugString() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, using(), HandleRequest(), if(), RelocateItems, catch() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, while(), Perpetuum.AdminTool.Economy, LoadAsync(), LoadAllBalancesAsync(), EconomyMoneySupplyRepository(), LoadTop10CorpAsync() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, ApplyEffect(), AcceptVisitor(), SetupEffect(), RemoveEffect(), SetRenewRequired(), OnApplyingEffect() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, SetDespawnTime(), SendDeviceDead(), OnDeviceDead(), ReloadRegistration(), SendDeviceCreated(), OnUnitsFound(), GetRegisteredCharacters() (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, foreach(), catch(), EnqueuePlayer(), Factory(), Update(), RemovePlayer(), ProcessQueue() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, TryCollectCoreConsumption(), CreateWarmUpEnergyState(), AcceptVisitor(), CreateActiveEnergyState(), Perpetuum.Zones.PBS.ProductionNodes, IsContributing(), OnEnterZone() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, IMineralConfiguration, if(), foreach(), return(), MineralConfigurationReader, ReadAll() (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, switch(), PauseProduction(), ResumeProduction(), ProductionInProgressRepository(), ProductionInProgress(), GetAll(), foreach() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.17
Nodes (12): Presence.cs, AddDebugInfoToDictionary(), ClearFlocks(), CreateFlock(), ToDictionary(), OnFlockNpcCreated(), Perpetuum.Zones.NpcSystem.Presences, RemoveFlock() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, while(), StackFSM, Pop(), Perpetuum.StateMachines, Push(), OnStateChanged() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, if(), catch(), foreach(), Stop(), InitRelayManager(), Map(), return() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, GetExclusionCategories(), GetDestination(), GetDestinations(), foreach(), ToString(), ICustomRiftConfigReader, IN() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, return(), OnLoadFromDb(), if(), ReloadItems(), Perpetuum.Groups.Corporations, AcceptVisitor() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, GetActivePresence(), for(), SapAttackers(), HasActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, NotImplementedException() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), BuildRenameSet(), BuildUpsertThreshold(), Perpetuum.AdminTool.EquipmentSets, BuildInsertSet(), BuildDeleteThreshold() (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, IEntityDefaultReader, GetByEid(), GetByName(), GetDefinitionsByCategoryFlag(), GetByCategoryFlags(), Get() (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, Perpetuum, IMessageSender, ICorporationMessageSender, SendToOnlineCharacters(), SendToClient(), SendToAll() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, EnqueueLayerUpdates(), CancelLogout(), Stop(), SendTerrainData(), ResetLogoutTimer(), SendPacket() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, for(), FloodFill(), while(), Perpetuum.Collections.Spatial, GetCells(), if() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, CancelLogout(), EnqueueLayerUpdates(), Stop(), SendTerrainData(), ResetLogoutTimer(), SendPacket() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Stop(), Refresh(), Perpetuum.Services.Insurance, Start(), RefreshAsync(), using() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, GetExternalIPAsync(), for(), GetAllMappingsAsync(), ReleaseSessionMappings(), RegisterMapping(), if(), ReleaseAll() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), Perpetuum.AdminTool.Views, OnReloadClick(), OnRemoveClick(), OnShowFlocksClick(), OnSaveClick() (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, TakeSnapshotAsync(), Stop(), Start(), TakeSnapshot(), Perpetuum.Services.Economy, if() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, Perpetuum.Items.Ammos, ModifyOptimalRange(), ModifyCycleTime(), ModifyFalloff(), if(), GetParentRobot() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TwoPointIslandValidator(), LoadAllValidators(), TargetSelectionValidator(), ITargetSelectionValidator, Perpetuum.Services.MissionEngine.MissionDataCacheObjects, ValidateSelectedPoints() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MissionTargetSuccessLogEntry, SendDrawFunctionFinished(), SendBitmapFinished(), DrawOneCategory(), DrawEllipseOnPoint() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, GetRequiredExtensions(), GetExtensionPrerequireTree(), GetExtensionsByAggregateField(), GetPrerequiredExtensionsOf(), GetExtensionName(), GetExtensionIDByName(), Extension() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, HandleRequest(), if(), using(), UnstackAmount, catch() (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo, HandleRequest(), if(), using(), CheckPvpState() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, VisitTerraformingOperation(), VisitLevelTerraformingOperation(), using(), Update(), VisitBlurTerraformingOperation(), switch(), Perpetuum.Zones.Terrains.Terraforming (+4 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, catch(), while(), StartServer(), PerpetuumServerService2(), if(), ServerStart() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, while(), OnSaveClick(), OnDiscardClick(), OnDeleteEntityClick(), OnPickCategoryClick(), OnAddStatClick(), EntityDetailView() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, GetEnumerator(), CharacterExtensionCollection(), GetAll(), foreach(), SelectById(), if() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, Perpetuum.Zones.RemoteControl, IsDetected(), if(), IsInRangeOf3D(), IsQualifyingTarget(), HunterDrone() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, ToString(), IsNeighbouring(), Perpetuum.Collections.Spatial, GetNeighbours(), ToArea(), FromXY(), Area() (+3 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, Perpetuum.AdminTool.Economy, while(), LoadInsuranceCoverageAsync(), LoadNicOutLast30Async(), LoadRawmatLast30Async(), if() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, OnPropertyChanged(), OptionalPropertyChangeEventHandler(), OptionalPropertyCollection, if(), Add() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, AddOwnerIncome(), using(), DoSiegeCorporationSharePayOut(), GetMySitesLog(), DoSiegeCorporationSharePayOutAsync(), foreach() (+3 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.18
Nodes (11): Module.cs, Unequip(), UpdateProperty(), GetPropertyModifiers(), ParentIsPlayer(), Perpetuum.Modules, SimulateRobotPropertyModifiers(), ToDictionary() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, if(), OutpostRelicManager(), RefreshBeam(), MakeRelic(), Perpetuum.Services.Relics, for() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, TeleportColumn(), OnEnterZone(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), OnRemovedFromZone(), if() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, while(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, TryGetMaxHomeRange(), TryGetMinSlope(), ToString(), foreach(), CompareTo() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CharacterTechTreeLogger(), GetLogEventRecords(), Perpetuum.Log, CorporationTechTreeLogger() (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, ToString(), Perpetuum.Services.MissionEngine.MissionStructures, GetIssuerCorporationByCategory(), FromRecord(), Insert(), Init(), ContainerLocator (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, SplittableLootGenerator(), LootGenerator(), GetGenerators(), Perpetuum.Services.Looting, GetInfos(), if() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, UpdateMemberRole(), UpdateLeader(), Update(), GetAll(), Insert(), Perpetuum.Groups.Gangs, GetGangIDByMember() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, ReadXmlResponse(), switch(), Open.Nat.Upnp, UpnpNatDeviceInfo(), IsValidControllerService(), CreateUdpClients(), for() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, if(), AddProperty(), CreateBeam(), HandleOffensivePVPCheck(), GetLineOfSight(), SendModuleStateToPlayer(), ModifyValueByOptimalRange() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, IsPointWithinRange(), Factory(), BoundingArea(), HighwaySegmentInfo, GetLiveHighwaySegments(), SubmitMore(), Update() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, if(), foreach(), AddComponent(), HasDuplicateIngredients(), Perpetuum.AdminTool.NewItem, UpdateCategory() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, PerpetuumException(), foreach(), CountNonDiagonalPlants(), Perpetuum.Zones.PlantTools, Deploy(), GetTargetPlantType(), using() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, ToDictionary(), Update(), Perpetuum.Data, while(), Insert(), CalculateHashCode() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, PerpetuumException(), GetHarvestedAmountPerCycle(), HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, if(), Factory() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, IsSearchAddress(), Open.Nat.Pmp, PmpNatDevice(), PmpSearcher(), foreach(), catch() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, CreateZoneRiftConfigFromRecord(), ZoneRiftConfigRepository(), ZoneRiftConfig(), GetZoneConfig(), GetMaxRifts(), Perpetuum.Services.RiftSystem (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, Perpetuum.Services.Channels, Update(), IChannelMemberRepository, HasMembers(), GetAllByCharacter(), Get() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetPropagatedPrimary(), TargetMostHatedOrClosest(), TargetWithinOptimal(), TryInvokeStrategy(), TargetRandom(), primaryLockSelectionStrategy(), GetStrategy() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, foreach(), BuildUpdatePackage(), Perpetuum.AdminTool.Packages, RawSqlChange(), BuildInsertPackageItem(), BuildDeletePackageItem() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, PwdBox_PasswordChanged(), OnTestClick(), Perpetuum.AdminTool.Views, OnSaveClick(), InitializeComponent(), ConnectionSettingsWindow() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, while(), ToAsync(), ToCompositeProcess(), Perpetuum.Threading.Process, AsyncProcess(), if() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Update(), Save(), Perpetuum.Zones.CombatLogs, Log(), CombatLogger(), catch() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), ProgressCounter(), if(), OnHandleMissionEvent(), ToDictionary(), ToString(), foreach() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.18
Nodes (11): SAP.cs, OnRemove(), OnTakeOver(), foreach(), SAPPlayerInfo(), if(), using(), AppendTopScoresToPacket() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, CheckFacilitySlots(), OnRemoveFromGame(), return(), GetStorage(), GetDockingBase(), CreateSystemStorage(), GetPricePerSecond() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, TryGetStanding(), Perpetuum.Services.Standing, ReloadStandingForCharacter(), WriteStandingLog(), SetStanding(), GetStandingsList() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, Perpetuum.EntityFramework, CompareTo(), Equals(), GetHashCode(), if(), TierInfo() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, if(), BuildInsertEntityWithStats(), ComputeDeleteChanges(), foreach(), ComputeChanges(), BuildStatChanges() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, ModulesFromDictionary(), CreateFromDictionary(), BuildComponents(), ItemsFromDictionary(), ItemScoreSum(), RobotTemplateFactory(), ToDictionary() (+3 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, Perpetuum.Zones.Blobs, if(), CalculateValue(), BlobEffectProperty(), UpdateBlob(), Update() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, OnRemoveClick(), if(), InitializeComponent(), OnReloadClick(), OnAddClick(), Perpetuum.AdminTool.Views (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, SetCommandRobot(), SetBandwidthUsage(), Scoop(), RemoveFromZone(), Perpetuum.Zones.RemoteControl, OnBeforeRemovedFromZone(), IsHostilePlayer() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, FillModuleActivators(), ComputeRetreatDistance(), ComputeRetreatDestination(), Enter(), ToAggressorAI(), WriteLog(), ShouldStopFleeing() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, SerializeObject(), if(), switch(), ConvertLong(), converter(), ConvertFloat(), ConvertInt() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, Start(), Stop(), Update(), _updater(), CompositeProcess(), AnonymousProcess() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, RelicZoneConfigRepository(), RelicZoneConfigReader(), Perpetuum.Services.Relics, GetTimeSpan(), GetMax(), GetZoneRelicConfiguration() (+3 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, OnEffectChanged(), EffectHandler(), ContainsToken(), foreach(), if(), RemoveEffects(), while() (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, OnEnterZone(), CreateWarmUpEnergyState(), CreateActiveEnergyState(), GetDebugInfo(), GetChargeAmount(), ToDictionary(), TryCollectCoreConsumption() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToRetreatIndustrialDroneAI(), ToAggressorAI(), ReturnToHomePosition(), WriteLog() (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), BeginSummonState(), AddSummoner(), Enter(), if(), Update(), WaitForSummonersState() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, Contains(), Clear(), ThreatManager, if(), Perpetuum.Zones.NpcSystem.ThreatManaging, Remove() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, DeleteNeutralStandings(), Delete(), IStandingRepository, InsertStandingLog(), InsertOrUpdate(), GetStandingLogs() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, PrivateCorporation(), PerpetuumException(), CanTransfer(), if(), LogTransaction(), GetMemberRole(), return() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, GetAll(), Insert(), GetAccessLevel(), GetBySteamId(), Perpetuum.Accounting, Update(), return() (+3 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, if(), AddProperty(), ConsumePlasma(), AcceptVisitor(), OnAction(), OnError() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Clear(), BeamService(), Add(), Remove(), if(), foreach() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, DrawWorstSpotsMap(), DrawEllipseOnPoint(), ArgumentOutOfRangeException(), WriteReportByType(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, if() (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, SetRole(), Perpetuum.Groups.Corporations, GetRelatedRemoveAccess(), HasAllRoles(), GetHighestContainerAccess(), HasRole(), ClearRole() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, Equals(), FromDbDataRecord(), GetHashCode(), Extension(), return(), Perpetuum (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, TopicChanged(), Perpetuum.Services.Channels, ChannelLogger(), MemberJoin(), IChannelLogger, ChannelLoggerFactory() (+3 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, ToPosition(), Position(), SampleEnvironment(), Perpetuum.Zones.Environments, Tile, ToDictionary(), FromDictionary() (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToString(), ToDictionary(), Multiply(), ResetToDefaultValue(), Perpetuum.Items, NormalizeExtensionBonus(), ArgumentOutOfRangeException() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, Start(), RemoveFirstProcess(), Perpetuum.Threading.Process, RemoveProcess(), IProcessManager, foreach() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): Presence.cs, CreateAndAddFlocks(), CreateAndAddFlock(), AddFlock(), OnUpdate(), Log(), if(), OnFlockAdded() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, Visit(), ScanItems(), OnTargetScanned(), foreach(), ContainerScannerModule (+3 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), GetAll(), Delete(), DeleteByID(), Get(), Perpetuum.Items.Templates (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, Perpetuum.Zones.Terrains.Materials.Plants, for(), foreach(), GetPlantRule(), GetPlantInfoForClient(), GetSpreadingBasedWinnerPlantType() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, Activate(), SparkActivator(), Ice(), if(), PerpetuumException(), Perpetuum.Services.MarketEngine (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, QuadTreeNode(), TryAdd(), Remove(), Perpetuum.Collections.Spatial, if(), GetNodes() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, Perpetuum.AdminTool.Entities, Set(), foreach(), if(), IsSet(), Bit() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, EquipmentSetsView(), Perpetuum.AdminTool.Views, OnAddMemberClick(), OnReloadClick(), OnFirstLoaded(), InitializeComponent() (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, SetParameters(), Timeout(), using(), ExecuteSingleRow(), DbConnectionFactory(), ExecuteNonQuery(), CommandText() (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, using(), MarketCleanUpService(), Perpetuum.Services.MarketEngine, if(), Update(), catch() (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, if(), CreateUpdateProfiler(), action(), ExecutionTimeOf(), for(), Profiler (+2 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, IRepository, Perpetuum, Update(), Insert(), Get(), Delete() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, BeamBuilder(), Beam(), NewBuilder(), Start(), if(), Perpetuum.Zones.Beams (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), ActiveCoreState(), PBSTurret(), Enter(), OnUpdate(), IsHostile(), IsHostileCorporation() (+2 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifactLoots(), ArtifactRepository(), DeleteArtifactsByMissionGuid(), GetArtifactInfo(), DeleteArtifact(), InsertArtifact() (+2 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, InitializeComponent(), EntitiesView(), while(), OnReloadClick(), Perpetuum.AdminTool.Views, OnShowAllCategoriesClick(), OnNewEntityClick() (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, using(), if(), HandleRequest(), TradeAccept(), lock(), Perpetuum.RequestHandlers.Trades (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetInsuranceDays(), GetFacilityInfo(), catch(), GetFeeExtensionBonus(), GetTimeExtensionBonus(), InsuranceQuery(), RealMaxSlotsPerCharacter() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), TeleportDescriptionRepository(), Insert(), GetAll(), CreateTeleportDescriptionFromRecord(), in() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, TransferCredit(), CharacterWalletHelper(), Perpetuum.Accounting.Characters, SubtractFromWallet(), GetWallet(), if() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, IVolunteerCEOService, GetVolunteer(), Perpetuum.Groups.Corporations, SendVolunteerStatusToMembers(), TakeOverCeoRole(), ClearVolunteer() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, FileLogger(), catch(), Factory(), foreach(), if(), while() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, Kill(), OnUpdate(), Perpetuum.Zones.PBS.DockingBases, SetDeconstructionRight(), OnEnterZone(), IsDeconstructAllowed(), AuthorizedCorpOfficers() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, OnReceived(), if(), Disconnect(), catch(), OnHandleSocketException(), OnProcessReceivedRawData(), while() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, HandleRequest(), UnpackItems(), using(), Perpetuum.RequestHandlers, CheckContainerType() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, ProcessHostiles(), SetLockForHostile(), BuildPath(), if(), CombatAI(), UpdatePrimaryTarget(), SetPrimaryUpdateDelay() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, RelayInfo, Factory(), Build(), Perpetuum.Services.Relay, if(), ConfigOnlyAllowAdmins() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, using(), DbQueryFactory(), TransactionScope(), Query(), Perpetuum.Data, CreateTransactionAsync() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, Initialize(), if(), LoadFromClone(), Perpetuum.AdminTool.NewItem, RemoveConfigRow(), HasDuplicateConfigColumns() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, ReadLock(), if(), Dispose(), Read(), Perpetuum.Threading, Write() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateSnapshot, OnPropertyChanged(), RefreshOriginalFromCurrent(), RobotTemplateRow(), OnIsQueuedChanged(), Perpetuum.AdminTool.Templates (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, ReturnToLocalPublicContainer(), PaybackReward(), TransportAssignment(), WriteLog(), PaybackHalfCollateral(), if(), DeleteFromDb() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, Perpetuum.Services.MissionEngine.Missions, CreateFromRecord(), Init(), foreach(), GetRunningMissionsSql(), LoadZoneTargets(), ToString() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, OnUpdate(), catch(), foreach(), IsHostileFor(), OnBeforeRemovedFromZone(), using(), Perpetuum.Zones.RemoteControl (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, UpdateProperty(), ShieldGeneratorModule(), if(), AcceptVisitor(), SetupEffect(), AddProperty() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): Layer.cs, Perpetuum.Zones.Terrains, SetArea(), SetValue(), if(), GetArea(), fixed(), CopyFromStreamToArea() (+2 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnPropertyChanged(), Entity(), OnEnlistTransaction(), if(), OnCompletedTransaction(), foreach(), OnSaveToDb() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, ToDictionary(), GetStorage(), foreach(), GetAll(), IZoneConfigurationReader, Perpetuum.Zones (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, UnusedLanguages(), while(), TryAddLanguage(), Perpetuum.AdminTool.Translations, TryAddKey(), Save(), RemoveRow() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, using(), ZoneTicket(), TryDecrypt(), if(), CreateAndEncryptFor(), GetCharacterFromEncryptedTicket() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, ObjectiveFilterOption(), BuildMaterialLists(), catch(), if(), IsCategoryMatch(), foreach(), ActivityTypeOption() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, IsUpdateValid(), Create(), Perpetuum.Players, foreach(), EnqueueMove(), ProcessQueue(), Start() (+2 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, catch(), Close(), OnLogoutClick(), OnOpenSettingsClick(), Perpetuum.AdminTool.Views, OnCommitClick() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnBalanceUpdating(), AccountWallet(), if(), GetBalance(), PerpetuumException(), SetBalance() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.20
Nodes (10): Flock.cs, RemoveMember(), Log(), OnAllMembersDead(), OnNpcCreated(), LootGenerator(), if(), CreateMemberInZone() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, UnitVisibility(), OnAction(), GetDamageBuilder(), Perpetuum.Modules, OnError(), ModifyValueByReactorRadiation(), AcceptVisitor() (+2 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, if(), Clear(), foreach(), HandleRequest(), for(), SetRadiusOnTeleports() (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Enter(), GetPlayer(), GetUnit(), AddUnit(), RemoveUnit(), IZone (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, GetPrototypePair(), GetProductionDuration(), GetItemReserchLevelByCalibrationProgram(), GetProductionPriceModifier(), GetOriginalDefinitionFromPrototype(), IsPrototypeDefinition(), Perpetuum.Services.ProductionEngine (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoForArtifact(), GenerateFakeInfoByChoosenPosition(), foreach(), PickClosestMissionLocation(), MissionTargetSuccessInfoGenerator(), PickClosestTerminalForProduction(), GenerateFakeInfoWithSearchOriginAndRandom() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, catch(), BackgroundProcess(), foreach(), using(), MarketModifyOrder(), Perpetuum.RequestHandlers.Markets (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): Item.cs, AddPropertiesToDictionary(), CanStackTo(), CheckOwnerOnlyCharacterAndThrowIfFailed(), if(), UpdateAllProperties(), StackTo(), Unstack() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, GetNextWave(), Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, OnSpawning(), GetActiveReinforcments(), FindSpawnPosition(), CheckState(), CheckMessage() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, RefreshOriginalFromCurrent(), OnIsQueuedChanged(), Perpetuum.AdminTool.Entities, OnPropertyChanged(), ApplySnapshot() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, Visit(), BuildReinforcePacket(), CalculateTime(), Perpetuum.Zones.Scanning.Scanners, if(), foreach() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), SetupEffect(), Perpetuum.Zones.Effects, OnRemoved(), CorporationEffect, if() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, GetOrLoadRobotForCharacter(), RobotHelper(), if(), LoadRobot(), IsSelected(), LoadRobotOrThrow() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, InitProperties(), Perpetuum.Robots, GetPropertyModifier(), UpdateRelatedProperties(), CheckCpuForModule(), BuildPropertiesDictionary(), CamouflageBonus() (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, switch(), using(), SocialConfirmPendingFriendRequest, Perpetuum.RequestHandlers.Socials, CreateMessageToClient(), if() (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, BlockingInfo(), CleanBlockingByDefinition(), ZoneExtensions, DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentByUnit(), Perpetuum.Zones, DrawEnvironmentForDecor() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, SetItemName, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, AffectedTile(), TerraformHandler(), foreach(), EnqueueTerraformingOperation(), ProcessAffectedPositions(), SendAffectedPositions(), if() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ToDictionary(), Perpetuum.Services.MissionEngine.MissionBonusObjects, RemoveBonus(), MissionBonusCollector, GetBonusWithConditions(), foreach() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, using(), HandleRequest(), PackItems(), Perpetuum.RequestHandlers.Zone.Containers, Perpetuum.RequestHandlers (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Rc4InitializeByte(), Encrypt(), for(), Perpetuum, Rc4(), lock() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, IsWallConditionsMatch(), if(), CheckNonConcreteAndThrow(), IsWallAmountMatch(), IsPositionValidForPlantingOrThrow(), for(), PlantSeedDeployer() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, Perpetuum.Zones.PBS.EnergyWell, OnLoadFromDb(), GetDebugInfo(), OnUpdateToDb(), PBSActiveObjectAction(), OnInsertToDb(), ToDictionary() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Update(), OnMessageReceived(), Perpetuum.Services.EventServices, Start(), Log(), Stop(), foreach() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, GetFittingPresetRepository(), CorporationFittingPresetRepository(), CharacterFittingPresetRepository(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset, Sender() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, ReadBytes(), for(), AppendByteArray(), BinaryStream(), AppendGuid(), AppendInt(), AppendLong() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, SqrDistance(), GetNeighbours(), for(), Point(), foreach(), Position(), if() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, AggregateFieldExtensions(), GetDefaultValue(), IsPublic(), switch(), return(), Perpetuum (+2 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), OnSpawned(), OnFlockAllMembersDead(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, RemoveFlock(), foreach() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, HasDuplicates(), LoadFromClone(), RemoveRow(), Perpetuum.AdminTool.NewRobot, foreach(), Initialize() (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, HandleRequest(), foreach(), ToDictionary(), ZoneSectorList(), ZoneSector, Perpetuum.RequestHandlers (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, GetSpecificMappingAsync(), catch(), GetAllMappingsAsync(), GetExternalIPAsync(), ToString(), RegisterMapping(), PmpNatDevice() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, LoadFromClone(), RemoveModPropertyRow(), RemoveAggModRow(), Initialize(), Perpetuum.AdminTool.NewItem, AddAggModRow() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, UnequipAmmoToContainer(), VisitAmmo(), InitAmmo(), AddChild(), GetAmmo(), ClearChildren(), CheckLoadableAmmo() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, if(), CanApplyEffect(), AddProperty(), OnError(), SetupEffect(), Perpetuum.Modules.EffectModules (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetToDeconstruct(), SendAttackAlert(), OnConstructionLevelChanged(), OnOrphanedStateChanged(), OnOnlineStatusChanged(), ForceDeconstruct(), if() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, GetAllByDockingBase(), Get(), Delete(), GetAllByCharacter(), GetAll(), Update(), Insert() (+2 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonCharacterPoints, SeasonTier, SeasonPackageItem, SeasonLeaderboardReward, SeasonObjective, SeasonActivityRate (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, using(), while(), UpdateRelics(), SpawnRelic(), DoGetRelicListDictionary(), RefreshBeam(), if() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, while(), ToInt(), LoadAllAsync(), if(), RobotTemplateEditorRepository(), Perpetuum.AdminTool.Templates (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Insert(), if(), GetAll(), foreach(), Delete(), Update() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), ToString(), GetEnablerExtension(), ToDictionary(), Traverse(), GetHashCode(), Perpetuum.Services.TechTree (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, AcceptVisitor(), Initialize(), if(), AreaBomb, foreach(), Perpetuum.Zones.Eggs (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, Perpetuum.Bootstrapper.Modules, foreach(), Load(), if(), ZonesModule, WeatherEventListener() (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, if(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetFinishedAndLastMissions(), GetSuccessfullyFinishedMissions(), GetFinishedPeriodicMissions(), ResetFinishedMissionsOnServer() (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, ProductionLine(), LoadByProductionId(), return(), IsActive(), if(), SetRounds(), GetDecalibratedEfficiencies() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, InitializeComponent(), if(), OnLoaded(), RequestBack(), SeasonsView(), Perpetuum.AdminTool.Views (+1 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, Update(), ToHomeAI(), Enter(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, if() (+1 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, if(), Authenticator(), AuthenticateAsync(), catch(), AuthOutcome, Perpetuum.AdminTool.Data (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, OnEnterZone(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), GetTargetUnits(), SetDespawnTime(), CheckDeploymentAndThrow(), ApplyEffect() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, if(), foreach(), BuildScanOneTileResultPacket(), Visit(), using(), Perpetuum.Zones.Scanning.Scanners (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, ToString(), SetData(), foreach(), PerpetuumException(), if(), Perpetuum (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, if(), GetEffectiveRateLabel(), OnPropertyChanged(), OnUnitScaleChanged(), OnPointsPerUnitChanged(), Perpetuum.AdminTool.Seasons (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, SeasonRow(), SeasonSnapshot, Perpetuum.AdminTool.Seasons, ApplySnapshot(), if(), CreateNew() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnOkClick(), OnDoubleClick(), OnCancelClick(), CategoryFlagsPickerWindow(), InitializeComponent(), if() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, using(), HandleRequest(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, PerpetuumException(), SparkTeleportUse() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, if(), AddStandingInfoToDictonary(), IHaveStandingLimit, ToString(), Perpetuum.Zones.PBS, PBSStandingController() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, Perpetuum.Zones.Terrains, SetTerrafomProtectionCircle(), SetConcreteCircle(), foreach(), CreateGarden(), ClearPlantsCircle(), ClearConcreteCircle() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, CombatSummary(), Perpetuum.Zones.CombatLogs, ToDictionary(), if(), switch(), Factory() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.22
Nodes (9): LandMine.cs, Perpetuum.Zones.LandMines, OnUpdate(), OnUnitsFound(), UpdateUnitVisibility(), IsInRangeOf3D(), GetNoticedUnits(), AcceptVisitor() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, GetAll(), CreateRobotTemplateRelationFromRecord(), foreach(), Get(), RobotTemplateRelations(), Perpetuum.Items.Templates (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, RawSqlChange(), BuildInsert(), Perpetuum.AdminTool.Editing, if(), ComputeBulkChanges(), foreach() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.22
Nodes (9): Mission.cs, GenerateMissionFromRecord(), ArgumentOutOfRangeException(), LoadIssuer(), if(), switch(), InitIssuer(), Mission() (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), if(), RawSqlChange() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, AcceptVisitor(), if(), CreateSuccessBeam(), MissionStructure(), Perpetuum.Services.MissionEngine.MissionStructures, IsBeamPublic() (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, RefreshTemplatesAsync(), RefreshEntitiesAsync(), while(), Perpetuum.AdminTool.Common, LookupCache, foreach() (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, if(), catch(), foreach(), PBSMakeConnection, HandleRequest() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, AcceptVisitor(), PublicContainer, Perpetuum.Containers, if(), return(), CreateWithRandomEID() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, CombatLogSaver(), Perpetuum.Zones.CombatLogs, CreateReportData(), foreach(), if(), SaveParticipantsToDb() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, while(), NotSupportedException(), DeletePortMapAsync(), MappingException(), if(), CreatePortMapListen(), InternalCreatePortMapAsync() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, if(), CreateSuccessBeam(), CanUseAndCheckError(), SimpleSwitch (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Perpetuum.Services.EventServices, EndEvent(), GetTimeRemained(), GetBonus(), Start(), Update(), Stop() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, ToString(), string(), GetHashCode(), FromObject(), Perpetuum.GenXY, FromDictionary(), IsEmpty() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, SetDespawnTime(), OnEnterZone(), foreach(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), GetTargetUnits(), ApplyEffect() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, SetActivePresence(), SapAttackerPresence(), DeactivatePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, IsActivePresence(), ReferenceEquals() (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, NewToken(), if(), EffectToken(), Equals(), GetHashCode(), ToString() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, ArtifactInfo(), DynamicArtifactInfo(), GenerateArtifactInfo(), NonPersistentArtifactInfo(), if() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, MarketAutoOrdersManager, ConsolidateStatisticsAsync(), ConsolidateStatistics(), Stop(), Start(), RecalculatePricesAndRenewOrdersAsync(), Update() (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, ToDictionary(), SetOwner(), Perpetuum.Zones.Intrusion, Get(), if(), IntrusionSiteInfo() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, Perpetuum.Services.ExtensionService, GetAllSchoolExtensions(), GetRobotComponentExtensionBonus(), GetAllSparkExtensions(), GetExtensions(), GetAllMajorExtensions(), foreach() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, EnqueuePlayer(), IZoneEnterQueueService, LoadPlayerAndSendReply(), GetQueueInfoDictionary(), SendReplyCommand(), Perpetuum.Zones (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, ReverseTensionedEaseInEaseOut(), TensionedEaseInEaseOut(), Perpetuum, Vector2(), DistanceFalloff(), DirectionToVector(), DirectionTo() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, if(), foreach(), GenerateRareMaterials(), CreateFromDbDataRecord(), RareMaterialInfo(), RareMaterialHandler() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, OnIsRefreshingChanged(), RefreshNow(), LoadAsync(), Perpetuum.AdminTool.ViewModels, catch(), CanRefreshNow() (+1 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, IEventProcessor, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, OnError(), OnNext(), OnCompleted() (+1 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, WithError(), ToCharacters(), ToCorporation(), SetData(), SetCommand(), if(), MessageBuilder() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, CreateEffect(), if(), EccmModule(), GetProperties(), OnAction(), Perpetuum.Modules.EffectModules (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, CreateBitmap(), Bitmap(), SaveBitmap(), if(), Perpetuum.Zones, CreatePassableBitmap() (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, ToGenxyString(), ToDictionary(), Perpetuum.Robots.Fitting, ModuleInfo(), if(), CreateFrom() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, LoadFromClone(), RemoveRow(), Perpetuum.AdminTool.NewItem, HasDuplicateFields(), Initialize(), foreach() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, if(), catch(), AsyncProcess(), while(), Update(), Stop() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, TerrainControlInfo, SetFlags(), return(), HasFlags(), ClearAllConcrete(), Equals() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, ToDictionary(), ICharacterSocial, SetFriendSocialState(), RemoveFriend(), Perpetuum.Services.Social, GetFriendSocialState() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, Perpetuum.Zones.PBS.CoreTransmitters, ToDictionary(), PBSCoreTransmitter(), if(), PBSActiveObjectAction(), AcceptVisitor() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, MembersCount(), Perpetuum.Zones.NpcSystem.Flocks, GetMembers(), SpawnAllMembers(), GetFlock(), foreach() (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, HasValidLoots(), GetRelicLoots(), Perpetuum.Services.Relics, GenerateLoot(), IRelicLoot, CreateRelicLootFromRecord() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, CanRefresh(), OnIsLoadingChanged(), foreach(), RefreshAsync(), EconomySinkEffectivenessViewModel(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, UnicastAddresses(), Open.Nat.Utils, IPAddressesProvider, ipExtractor(), GatewayAddresses(), DnsAddresses() (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, OnCommited(), CharacterWallet(), OnBalanceUpdating(), GetBalance(), SetBalance(), switch() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Discard(), Perpetuum.AdminTool.ViewModels, EnqueueDelete(), OnRowChanged(), RemoveSelectedStat(), EntityDetailViewModel(), Save() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, EffectiveAmount(), ProductionComponent(), ProductionLiveComponent, switch(), Perpetuum.Services.ProductionEngine, ToDictionary() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, UpdateMovement(), while(), SupportAI(), BuildPath(), EnsureLock(), foreach(), if() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, Visit(), RandomizeDirection(), if(), foreach(), BuildPacket() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, ArgumentOutOfRangeException(), TerrainsModule, Load(), foreach(), Perpetuum.Bootstrapper.Modules, if() (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, QueueSave(), foreach(), if(), catch(), Perpetuum.AdminTool.ViewModels, LoadAsync() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ToString(), Perpetuum.Zones.NpcSystem.Reinforcements, ReferenceEquals(), IsActivePresence(), SetActivePresence(), NpcReinforcementWave() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, IsBanned(), Perpetuum.Services.Channels, UnBanAll(), UnBan(), IChannelBanRepository, GetBannedCharacters() (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), HandleRequest(), foreach(), if(), MarketAddCategory(), Perpetuum.RequestHandlers.Markets (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemableItemInfo(), foreach(), for(), if(), GoodiePackHandler(), Redeem(), RedeemDone() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, ArtifactScanner(), if(), Perpetuum.Zones.Artifacts.Scanners, SpawnNpcs(), foreach(), Scan() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, Stop(), Start(), RefreshQueue(), Update(), foreach(), catch(), EnqueueAccount() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.22
Nodes (9): Gate.cs, using(), HasAccess(), UseGateWithCharacter(), OpenOrClose(), if(), Gate(), for() (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), if(), GetResearchLevelByDefinition(), IsMatchingWithItem(), GetResearchLevel() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, ClearTrade(), Perpetuum.Services.Trading, if(), lock(), GetTrade() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, WriteLog(), UpdateMovement(), CoveringAI(), PruneInactiveHostiles(), if(), foreach(), BuildPath() (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, if(), GetLogEventRecords(), GetAll(), CreateLogEventFromRecord(), Perpetuum.Services.TechTree, WriteLog() (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), catch(), PrepareDeliverOneAssignment(), if(), foreach(), AdministerDelivery(), using() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, using(), catch(), if(), Perpetuum.RequestHandlers.Zone, foreach(), HandleRequest() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Perpetuum.Services.Channels, UnBan(), UnBanAll(), IsBanned(), ChannelBanRepository, Ban() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, OnRepair(), AcceptVisitor(), OnAction(), OnError(), if(), Perpetuum.Modules (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, if(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterRetreatAI(), ToHunterApproachAI(), Enter() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, using(), DirectMessenger(), HandleMessage(), if(), Perpetuum.Services.EventServices, NpcChatEcho() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, MineralScanResultItem(), Perpetuum.Zones.Scanning.Results, ToDictionary(), return(), if(), ToScanResult() (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, WriteRegistersToDb(), DeleteRegisteredMembers(), Perpetuum.Zones.ProximityProbes, foreach(), GetRegisteredMembers(), PBSRegGetEidsByRegisteredCharacter() (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, ApplyEffectModifiers(), CheckAccuracy(), GetDamageBuilder(), AcceptVisitor(), CalculateValue(), UpdateProperty(), Perpetuum.Modules.Weapons (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, Perpetuum.Accounting.Characters, NotImplementedException(), Remove(), GetAllByAccount(), GetAll(), Get() (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.22
Nodes (9): Creature.cs, Perpetuum.Zones.NpcSystem, switch(), UpdateUnitVisibility(), UpdatePlayerVisibility(), SelectOptimalLockTargetFor(), OnUnitEffectChanged(), OnUnitVisibilityUpdated() (+1 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, Write(), if(), NpcDeathLogEvent, PlayerDeathLogger(), GetHistory(), Perpetuum.Players (+1 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, Perpetuum.Timers, IsPassed(), Reset(), Update(), action(), IntervalTimer() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, GetTargetContainer(), using(), Perpetuum.RequestHandlers, HandleRequest(), if(), CreateItem() (+1 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, foreach(), GetEntry(), IsInOperationRange(), Perpetuum.Services.ItemShop, ItemShopEntry(), Buy(), CreateItemShopEntryFromRecord() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, Perpetuum.Zones.Effects, foreach(), EffectTargetSelector(), OnRemoved(), GetTargets(), OnTick(), AuraEffect (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, Build(), SetInvolvedCharacter(), Perpetuum.Common.Loggers.Transaction, SetCharacter(), SetCreditBalance(), SetCreditChange(), TransactionLogEventBuilder (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, SelectOpposingAlliance(), if(), GetIndustrialCorpByAlliance(), LoadAllianceInfo(), GetAllianceEidByRace(), IsCorporationDefault(), GetAllDefaultCorporationEid() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, IsExistingIndex(), AcceptVisitor(), foreach(), CoinQuantity(), CheckConsistency(), ToString(), LoadIssuer() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectDefaultModifiersDictionary(), GetEffectInfosDictionary(), Perpetuum.Zones.Effects, GetEffectInfo(), GetEffectDefaultModifiers(), foreach() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, CreateTeleportStrategy(), Perpetuum.RequestHandlers.Zone, VisitMobileStrongholdTeleport(), VisitMobileWorldTeleport(), HandleRequest(), using(), GetTeleport() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, Perpetuum.Items, if(), Visit(), ItemEnablerExtensionChecker(), CheckExtensions(), Check() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), Perpetuum.Services.Channels, Insert(), Channel(), ChannelRepository(), GetAll() (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), ProcessAreaHelper(), return(), if(), AcceptVisitor(), FillBufferWithCurrentAltitude(), DoTerraform() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, OnPropertyChanging(), if(), NullProperty(), OnPropertyChanged(), OnAfterPropertyChanging(), CalculateValue(), Update() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, ChannelLogger(), if(), Load(), Perpetuum.Bootstrapper.Modules, LoggersModule, LoggerCache() (+1 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, Perpetuum.RequestHandlers.Zone, ZoneSmooth, return(), HandleRequest(), if(), CalculateBufferOffset() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SendStandingDataChangedToHosts(), StandingsHolder(), StandingHandler(), SetStanding(), OnStandingUpdated(), if(), foreach() (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, if(), ComputeBulkChanges(), foreach(), BuildInsert(), BuildDelete(), Perpetuum.AdminTool.Editing (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, UpdateMemberRole(), UpdateLeader(), Perpetuum.Groups.Gangs, IGangRepository, DeleteMember(), GetGangIDByMember() (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneRemoteRepairAmount(), ModifyDroneArmorMax(), ModifyDroneDamage(), ModifyDroneHarvestingAmount(), Initialize(), ModifyDroneMiningAmount(), AcceptVisitor() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, GetCorporationApplications(), GetApplicationsByCharacter(), ToDictionary(), GetApplications(), Perpetuum.Groups.Corporations.Applications, DeleteAll() (+1 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, RawSqlChange(), foreach(), if(), BuildInsert(), BuildDelete(), ComputeBulkChanges() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, if(), Enter(), ActiveEnergyState(), EnergyStateFactory(), foreach(), PBSHighwayNode(), RefreshAll() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, CpuProperty(), CalculateValue(), AddProperty(), PowerGridProperty(), SimulateFitting(), if(), foreach() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, foreach(), AddMember(), Factory(), ReprocessSession(), WriteSessionToSql(), Perpetuum.Services.ProductionEngine (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, GetConfigMissionsByCategoryAndLevel(), CheckTutorialMissions(), IsMissionRunningWithThisCategory(), Perpetuum.Services.MissionEngine, IsConfigMissionAvailable(), IsRandomMissionAvailable(), IsMissionRunningWithThisCategoryAndLevel() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.22
Nodes (9): Lock.cs, Lock(), Cancel(), AcceptVisitor(), LockEventHandler(), Perpetuum.Zones.Locking.Locks, switch(), Start() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSPrototyperEnablerNode, PBSMillEnablerNode, PBSReprocessEnablerNode, PBSRefineryEnablerNode, PBSCalibrationProgramForgeEnablerNode, PBSRepairEnablerNode, PBSResearchLabEnablerNode (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, return(), Contains(), Clear(), Remove(), EntityDynamicProperties, Perpetuum.EntityFramework, ToGenxyString() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, Perpetuum.AdminTool.ViewModels, OnShowPackagesChanged(), if(), foreach(), OnIsInDetailChanged(), BackToList(), ShowSeasons() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, IRelicManager, Update(), GetRelicListDictionary(), ForceSpawnRelicAt(), Stop(), Perpetuum.Services.Relics (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, if(), AppendEntityInsert(), foreach(), FormatConfigValue(), Build(), RawSqlChange() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, if(), RunAction(), GetNodesByArea(), GenerateNewNode(), WriteLog(), TryGetNode(), AddNode() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, using(), ContainerMover, Perpetuum.RequestHandlers, HandleRequest(), if(), foreach() (+1 more)

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, if(), HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.TechTree, TechTreeDonate()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, Perpetuum.RequestHandlers.Trades, TradeBegin(), if(), HandleRequest(), CheckTradersAndThrowIfFailed(), catch()

### Community 790 - "Entity (Community 790)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, ToDictionary(), OnMemberDead(), Perpetuum.Zones.NpcSystem.Flocks, GetRespawnTime(), GetNextSpawnTime(), ToString(), Update()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), CalculateValue(), if(), switch(), SpeedMaxProperty(), Perpetuum.Units.ItemProperties

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, ResetLineOfSight(), UnitVisibility(), ExpiringLosHolder(), GetLineOfSight(), if(), Perpetuum.Units

### Community 811 - "Entity (Community 811)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, PayAsArtifact(), Log(), if(), MissionTargetRewardCalculator(), PayQuantityAndReward(), PayReward(), PayAsMineral()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Remove(), Perpetuum.Services.ExtensionService, CharacterExtensions(), if(), Get(), Clear()

### Community 823 - "Entity (Community 823)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Enter(), SelectPrimaryTarget(), Exit(), AttackHostile(), Perpetuum.Zones.NpcSystem.AI, Update()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, Visit(), GetSolvableRandomMissionsAtLocation(), if(), GetRaceSpecificCoinDefinition(), MissionLocation(), PerpetuumException(), UpdatePositionById()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, IsInRange(), if(), IsApproximatelyEqual(), Clamp(), return(), IsZero(), Mix()

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, using(), if(), ExtensionRevert, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Extensions

### Community 698 - "Entity (Community 698)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, Perpetuum.Groups.Corporations, GetAnyInfoDictionary(), LoadCorporateInfo(), FlushCache(), Get(), ToDictionary(), RemoveFromCache()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, using(), ZonePutPlant, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), InitItems(), foreach(), EntitiesModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 723 - "Entity (Community 723)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), Perpetuum.AdminTool.Views, NpcLootView(), OnAddClick(), InitializeComponent(), OnReloadClick(), OnSaveClick()

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, GetInfo(), AddInfoToDictionary(), TechTreeService(), Perpetuum.Services.TechTree, GetUnlockedNodes(), NodeUnlocked()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, ToDictionary(), Spark, Perpetuum.Services.Sparks, foreach(), DeleteRelatedExtensions(), SetRelatedExtensions()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToString(), ToDictionary(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, SetComponentsFromRunningTargets(), CollectComponentsFromIndustrialMissions(), OnInsertToDb(), SetTargetDefinition()

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, DoDecay(), if(), OnUpdate(), ResetDecayTimer(), Perpetuum.Zones.Intrusion, OutpostDecay()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, IncrementPlayerScore(), AppendPlayerTopScoresToPacket(), AppendTopScoresToPacket(), GetPlayersInSAPRange(), Perpetuum.Zones.Intrusion, RemovePlayerInfo(), OnUpdate()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), Perpetuum.AdminTool.ViewModels, LoginViewModel(), Cancel(), LoginAsync(), OpenSettings()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Perpetuum.Collections, if(), Enqueue(), while(), TryDequeue(), PriorityQueue()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, MtProductRepository, Perpetuum.Accounting, GetAll(), Get(), CreateMtProductFromRecord(), if()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, BuildMessageBody(), BuildHttpWebRequest(), catch(), GetXmlDocument(), foreach(), Open.Nat.Upnp, MappingException()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, OnAddClick(), AddLanguageWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, if(), HunterSelfDestructAI(), Enter(), Update(), RepathToTarget()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToString(), ToDictionary(), Perpetuum.Services.Channels, HasRole(), ChannelMember()

### Community 625 - "Entity (Community 625)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsWalkable(), EnqueueKill(), IsHostile(), if(), SetEP(), SearchForMissionOwnerAndSubmitKill(), Npc()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), AddSetThresholdWindow(), if(), InitializeComponent(), OnCancelClick()

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ZoneDecorDelete, using(), PerpetuumException()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, SetCurrentWeather(), IWeatherService, GetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 645 - "Entity (Community 645)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, Initialize(), AddEnablerExtension(), AddTechTreeRow(), AddResearchCost(), Perpetuum.AdminTool.NewItem, var(), LoadFromClone()

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), DiscordPinStateRepository, Perpetuum.Services.EventServices, if(), return()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels, OnCategoryFilterChanged(), catch(), Translate(), RefreshAsync(), AutoMarketOrdersViewModel()

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, Perpetuum.Zones.Teleporting, if(), IsValid(), GetRandomTargetPosition(), ToDictionary(), TeleportDescription

### Community 622 - "Entity (Community 622)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddKey(), TryAddLanguage(), TranslationsViewModel(), Save(), Perpetuum.AdminTool.ViewModels, RemoveSelected(), Load()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, while(), return(), MatchesAnyRoot(), BuildFilteredList(), CategoryFlagsMask(), GetTierLabel(), Perpetuum.AdminTool.Packages

### Community 627 - "Entity (Community 627)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, if(), InsuranceDescription, InsurancePayOut(), ToString(), PayOut(), Perpetuum.Services.Insurance

### Community 647 - "Entity (Community 647)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, AppendToPacket(), LootItem(), ToString(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, PickRandomItem(), WeightInfo(), LotteryItem(), AcceptVisitor(), if(), Perpetuum.Items

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, QueueSave(), AutoMarketTradeListViewModel(), AddItem(), LoadAsync(), catch(), Perpetuum.AdminTool.ViewModels, Remove()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, using(), Perpetuum.RequestHandlers.Corporations, CorporationRentHangar(), if(), HandleRequest(), PerpetuumException()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AdminMissionStartByRequest(), MissionStartForRequest(), using(), while(), StartMission(), StartAsync()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, IExtensionReader, Perpetuum.Services.ExtensionService, GetExtensions(), GetCharacterDefaultExtensions(), GetEnablerExtensions(), GetRobotComponentExtensionBonus()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, TestAsync(), BuildSnapshot(), ConnectionSettingsViewModel(), Save(), Perpetuum.AdminTool.ViewModels, var()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, Perpetuum.AdminTool.Entities, if(), foreach(), CategoryFlagsCatalog(), Describe(), Entry()

### Community 814 - "Entity (Community 814)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, GetMaterialExtensionBonus(), foreach(), GetAdditiveComponent(), GetFacilityInfo(), return(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, typeof(), Perpetuum.Bootstrapper.Modules, GetCommands(), Load(), CommandsModule, foreach()

### Community 803 - "Entity (Community 803)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, GetTerminalPositionsFromZone(), foreach(), GetRandomPointSpotsFromTargets(), GenerateMissionSpotsFromPositions(), MissionSpot(), MissionSpotStat(), if()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, UnitScannerModule, ScanItems(), Perpetuum.Zones.Scanning.Modules, if(), foreach(), BuildScanResultPacket(), OnTargetScanned()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, MineDetectorModule(), AcceptVisitor(), AddProperty(), if(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, ValidatePlayer(), TeleportPlayerValidator(), if(), switch(), TeleportUse(), VisitTeleport(), VisitMobileTeleport()

### Community 683 - "Entity (Community 683)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TryInvokeStrategy(), TargetRichestTile(), TargetPoorestTile(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialTargetSelectionStrategy(), GetStrategy(), TargetRandomTile()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 675 - "Entity (Community 675)"
Cohesion: 0.25
Nodes (8): Transactional.cs, Transactional, SetValue(), Prepare(), GetValue(), Commit(), Perpetuum.Data, Rollback()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, LogsToDictionary(), in(), ClearLog(), and(), ContainerLogEntry, SaveToDb(), Perpetuum.Containers

### Community 688 - "Entity (Community 688)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, switch(), Perpetuum, IsAnyPrivilegeSet(), IsAny(), IsAdminOrGm(), return()

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, GetAll(), Add(), Delete(), Update(), NpcSafeSpawnPointsRepository(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, Perpetuum.AdminTool.Views, RobotTemplateEditorWindow(), OnOkClick(), OnCancelClick(), InitializeComponent(), if()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, HandleRequest(), foreach(), if(), MarketInsertAverageForCF(), Perpetuum.RequestHandlers.Markets, using()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, HandleRequest(), ListContainer, using(), CheckContainerType(), CheckFieldTerminalRange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, Perpetuum.RequestHandlers, using(), if(), foreach(), HandleRequest(), MineralScanResultMove

### Community 834 - "Entity (Community 834)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, foreach(), WriteRobotPrices(), MarketRobotPriceWriter(), Update(), if()

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, if(), CalculateValue(), Perpetuum.Units, IsRelated(), foreach(), UnitProperty()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, if(), HandleRequest(), foreach(), using(), ReturnCorporationOwnderItems(), Perpetuum.RequestHandlers

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, ILayer, GetArea(), GetValue(), SetValue(), Perpetuum.Zones.Terrains, SetArea()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, while(), RandomWalkMineralNodeGenerator(), if(), GenerateNoise(), foreach(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, if(), GangSetRole(), HandleRequest(), using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs

### Community 662 - "Entity (Community 662)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, using(), TakeOverCeoRole(), Perpetuum.Groups.Corporations, ClearVolunteer(), AddVolunteer(), catch(), GetVolunteer()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAll(), Get(), CharacterProfileRepository, CreateCharacterProfileFromRecord(), GetAllByAccount()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, CentralBank, AddAmount(), ICentralBank, Perpetuum.Common, SubAmount(), Update()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, OnAddClick(), AddAutoMarketItemWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), InitializeComponent(), AddFlockRowWindow(), foreach()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, OnApplyEffect(), CollectCoreConsumption(), foreach(), GetTargetUnits(), Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged(), PBSEffectEmitter

### Community 829 - "Entity (Community 829)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, Perpetuum.AdminTool.Economy, LoadConfigAsync(), LoadPricesAsync(), EconomyInsuranceRepository(), while(), RecalculateAsync()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Start(), Update(), SelectRandomDirection(), Perpetuum.Zones.Movements, if(), RandomMovement()

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, if(), DoHarvesting(), AcceptVisitor(), Perpetuum.Modules, RemoteControlledHarvesterModule(), OnAction()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantRuleLoader(), LoadPlantRulesWithOverrides(), foreach(), if(), LoadRuleByName()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, AcceptVisitor(), Equals(), if(), ToString(), UnitLock(), Perpetuum.Zones.Locking.Locks

### Community 757 - "Entity (Community 757)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithOptimalRange(), WithSourcePosition(), WithFalloff(), if(), WithAttacker(), WithDamage(), WithExplosionRadius()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, if(), AddProperty(), AcceptVisitor(), TargetPainterModule(), SetupEffect(), Perpetuum.Modules.EffectModules

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, ToDictionary(), Perpetuum.Services.ExtensionService, GetHashCode(), ExtensionBonus(), if(), Equals()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, LoginQueueService(), lock(), if(), DequeueAccountInfo(), SignInInfo(), while(), SendQueueInfoToWaitingClients()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, ZoneDrawRamp, using(), PerpetuumException(), MixValues(), HandleRequest(), Perpetuum.RequestHandlers.Zone, RampSample

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, if(), AcceptVisitor(), GetByName(), SystemContainer(), return(), Perpetuum.Containers.SystemContainers

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Trashcan, Perpetuum.Containers.SystemContainers, Get(), MoveToTrash(), IsItemTrashed()

### Community 620 - "Entity (Community 620)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, switch(), RegisterDamage(), Perpetuum.Modules.AdaptiveAlloy, SetupEffect(), SetRenewRequired(), while(), Unequip()

### Community 619 - "Entity (Community 619)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, var(), TotalIn(), catch(), Perpetuum.AdminTool.ViewModels, EconomyNicFlowViewModel(), RefreshAsync(), CanRefresh()

### Community 618 - "Entity (Community 618)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, Equals(), Perpetuum.Zones.Terrains, HasFlags(), return(), BlockingInfo(), SetFlags()

### Community 617 - "Entity (Community 617)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, OnIsLoadingChanged(), AutoMarketRawMaterialsViewModel(), foreach(), catch(), CanRefresh(), RefreshAsync(), Perpetuum.AdminTool.ViewModels

### Community 613 - "Entity (Community 613)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, if(), EnergyDispersionEventArgs(), AddProperty(), EnergyDispersionModule(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 612 - "Entity (Community 612)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), ToItem(), ToDictionary(), Perpetuum.Zones.Scanning.Results, MineralScanResult()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, GetAll(), CreateIZGroupFromRecord(), CreatePresenceConfigurationFromRecord(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Update(), GetAll(), Add(), Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ISafeSpawnPointsRepository

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVolunteerForCeo(), if()

### Community 616 - "Entity (Community 616)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, Perpetuum.AdminTool.ViewModels, if(), BitItem(), foreach(), AttributeFlagsPickerViewModel(), ComposeValue()

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, if(), EquipModule(), foreach(), ChangeModule(), IsRobotAllowed(), return(), InitModules()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, ProcessStuff(), ProcessEnquedAreas(), Init(), for(), foreach(), if(), PBSHighwayHandler()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, if(), foreach(), Compute(), EquipmentSetBonusResult(), EquipmentSetBonusCalculator()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, foreach(), GetAll(), GetDestinationZones(), MobileTeleportZoneMapCache(), Perpetuum.Zones.Teleporting, IMobileTeleportToZoneMap

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), GenerateMineralNode(), if(), VisitMineralLayer(), VisitGravelLayer()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), MatchesFilter(), foreach(), if(), AddSetThresholdViewModel()

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Insert(), IChannelRepository, Delete(), GetAll(), Perpetuum.Services.Channels, Update()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, Perpetuum.AdminTool.Export, PartRef(), ExportAsync(), ParsePartIds(), var(), while(), return()

### Community 639 - "Entity (Community 639)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, NPCBaseSpawnState(), OnSpawned(), for(), GrowSpawnState(), if(), GrowthState(), NPCBaseGrowthState()

### Community 614 - "Entity (Community 614)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, Perpetuum.AdminTool.Templates, CreateNew(), ApplySnapshot(), RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), RobotTemplateRelationRow()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, OnSaveClick(), OnAddClick(), InitializeComponent(), OnReloadClick(), while(), Perpetuum.AdminTool.Views, RobotTemplateRelationsView()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Factory(), EnqueueProgressInfo(), AddKeys(), DeliveryHelper(), Perpetuum.Services.MissionEngine.MissionTargets, if()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories, GetAll(), CreateUnit(), catch(), if()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, if(), CheckTargetConsistency(), Log(), PerpetuumException(), switch(), ResetMyDictionary(), SetTargetPosition_ConfigTarget()

### Community 781 - "Entity (Community 781)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, Perpetuum.Modules.EffectModules, if(), AddProperty(), AcceptVisitor(), TargetBlinderModule(), SetupEffect()

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, Format(), ChatLogFormatter, ChatLoggerFactory(), ChatLogEvent(), Perpetuum.Common.Loggers, LogMessage()

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, if(), GetTargets(), GangEffect, OnTick(), Perpetuum.Zones.Effects, OnRemoved()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, if(), AcceptVisitor(), GetTrainingCorporation(), TrainingDockingBase(), Perpetuum.Zones.Training, return()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Start(), SetStart(), Perpetuum.Timers, Reset(), Update(), TimeKeeper()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, while(), Perpetuum, action(), for(), default(), IsNullOrEmpty(), return()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, Perpetuum.Zones.Locking, ILockVisitor, LockVisitor, VisitUnitLock(), VisitTerrainLock(), VisitLock()

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, Perpetuum.Zones.Finders.PositionFinders, FindPositionWithinIsland(), Find(), if(), while(), RandomPassablePositionFinder()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule(), DoExtractMinerals(), if(), AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, if(), Perpetuum, LineTo(), GetAngle(), for(), IsInRange()

### Community 756 - "Entity (Community 756)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, Perpetuum.EntityFramework, foreach(), DeleteTreeButNotRoot(), ForceUpdate(), DeleteTree(), LoadOrThrow()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, KillingBlowEventArgs, CombatEventArgs, DemobilizerEventArgs, DamageTakenEventArgs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors

### Community 747 - "Entity (Community 747)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, Perpetuum.AdminTool.ViewModels, MatchesFilter(), AddAutoMarketItemViewModel(), if(), foreach(), OnFilterTextChanged()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, Perpetuum.AdminTool.Npc, CreateNew(), ApplySnapshot(), PresenceSnapshot, RefreshOriginalFromCurrent(), PresenceRow()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc, FlockSnapshot

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, ZoneEnterQueueService(), while(), OnQueueChanged(), if(), LoadPlayerAndSendReply(), lock(), SendReplyCommand()

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), if(), SparkTeleportSet(), using(), PerpetuumException()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, if(), Factory(), catch(), DoTeleportAsync(), TeleportWithinZone(), Perpetuum.Zones.Teleporting.Strategies

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Update(), Perpetuum.Timers, CreateWithRandom(), _action(), if(), TimerAction()

### Community 819 - "Entity (Community 819)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, InitializeComponent(), OnAddClick(), foreach(), AddPresenceRowWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, return(), PerpetuumException(), if(), EndResearch(), CalculateFinalResearchTimeSeconds(), CalculateMaterialAndTimeEfficiency(), LoadItemAndResearchKit()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, Perpetuum.Zones.NpcSystem, HasActivePresence(), GetNextPresence(), GetAllActivePresences(), GetActivePresence(), INpcPresences

### Community 824 - "Entity (Community 824)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, Perpetuum.Modules, AddProperty(), CreateAndConfigureRcu(), if(), SupportRemoteControllerModule(), SetupEffect()

### Community 827 - "Entity (Community 827)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, GameTimeInfo(), FromTime(), FromCurrentTime(), Perpetuum.Services.Daytime, GetDayState(), if()

### Community 815 - "Entity (Community 815)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, HandleRequest(), catch(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, TradeSetOffer(), lock()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.25
Nodes (8): Mapping.cs, Equals(), ShoundRenew(), Open.Nat, GetHashCode(), IsExpired(), ToString(), switch()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceLoad, LoadAllAsync(), Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), PresenceRepository()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, GetInfos(), GetGenerators(), Generate(), Perpetuum.Services.Looting, ISplittableLootGenerator, ILootGenerator

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, if(), foreach(), ApplySetEffect(), Update(), Perpetuum.Robots.EquipmentSets, SetBonusEffectApplicator

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): Coin.cs, RemoveFromContainer(), Perpetuum.Services.ItemShop, AddInfoToDictionary(), CreateASICoin(), if(), CreateTMCoin(), PerpetuumException()

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, AcceptVisitor(), BlurTerraformingOperation(), foreach(), if(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, NpcReinforcements(), CreateOreNPCSpawn(), CreateNpcBossAddSpawn(), CreateFromRecord()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, FindArtifactPosition(), GetNextArtifactType(), GenerateArtifacts(), foreach(), while(), Perpetuum.Zones.Artifacts.Generators, HasArtifacts()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, RobotInventory, SendUpdateToOwnerAsync(), ReloadItems(), AcceptVisitor(), Perpetuum.Robots, AddItem(), RelocateItem()

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, GetArtifacts(), CreateArtifactFromRecord(), GetArtifactInfo(), GetArtifactLoots(), Perpetuum.Zones.Artifacts.Repositories, if()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, if(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Undock, Perpetuum.RequestHandlers

### Community 681 - "Entity (Community 681)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, StackItems, using(), HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers

### Community 686 - "Entity (Community 686)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, InfiniteBoxContainer, if(), AcceptVisitor(), Create(), Perpetuum.Containers, return()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), LimitedCapacityContainer, GetMaximalQuantity(), CheckCapacityAndThrowIfFailed(), AcceptVisitor(), AddItem(), Perpetuum.Containers

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), Perpetuum.Server, foreach(), DisplayException(), catch(), if()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, GetAll(), Get(), NotImplementedException(), CachedReadOnlyRepository(), Perpetuum, Remove()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, ListenerHelper(), AcceptSocketCallback(), if(), catch(), Start(), Perpetuum.Network

### Community 693 - "Entity (Community 693)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, Perpetuum.RequestHandlers.Zone, KioskSubmitItem, if(), HandleRequest(), using(), PerpetuumException()

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, TryActiveModule(), ModuleActivator(), if(), Perpetuum.Zones.NpcSystem.AI, Visit(), Update()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Update(), Insert(), IMineralNodeRepository, GetAll(), Delete(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 696 - "Entity (Community 696)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, Get(), foreach(), Insert(), LoadAllConfig(), Update(), PerpetuumException(), Perpetuum.Zones.NpcSystem.Flocks

### Community 674 - "Entity (Community 674)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, ToDictionary(), while(), Perpetuum.Zones.Terrains.Materials.Plants, IsBlocking(), if(), GetNextState(), PlantPhase

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, SeasonWizardWindow(), Perpetuum.AdminTool.Views, InitializeComponent(), if(), Close(), OnFinishOrNextClick()

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), MissionForceAbort(), CharacterCleaner(), CleanUp(), if(), Perpetuum.Accounting.Characters

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, OnUpdate(), IRoamingPresence, OnSpawned(), Log(), Perpetuum.Zones.NpcSystem.Presences, RoamingPresence()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, NotImplementedException(), Get(), Insert(), Delete(), CreateVolunteerCEOFromRecord(), Update(), Perpetuum.Groups.Corporations

### Community 660 - "Entity (Community 660)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, WriteLogEventToDb(), Perpetuum.Groups.Corporations.Loggers, Factory(), GetHistory(), CorporationLogger(), SetMemberRole()

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, if(), GangSetLeader(), HandleRequest(), PerpetuumException(), using(), Perpetuum.RequestHandlers.Gangs

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, Perpetuum.Groups.Corporations, GetBalance(), OnCommited(), OnBalanceUpdating(), CorporationWallet(), SetBalance()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, WithDuration(), Build(), foreach(), EffectBuilder(), if(), WithPropertyModifier(), WithOwner()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, Convert(), AttributeFlagsDescriptionConverter, CategoryFlagsDescriptionConverter, if(), Perpetuum.AdminTool.Common, ConvertBack()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), PerpetuumException(), GangLeave(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), if()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterApproachAI(), ToHunterPatrolAI(), HunterDroneAI(), ToHunterRetreatAI(), ToHunterSelfDestructAI()

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), InitComponents(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), foreach(), if(), ResetTimer()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, Start(), Perpetuum.Threading.Process, AddProcess(), RemoveProcess(), UpdateLoop(), while(), Stop()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), Update(), TimeTracker(), Perpetuum.Timers, Extend(), Reset()

### Community 702 - "Entity (Community 702)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Perpetuum.Threading.Process, Create(), AnonymousProcess(), Stop(), Update(), Start()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), if(), using(), SendRobotTemplateListWhenTransactionCompleted(), RobotTemplateAdd()

### Community 707 - "Entity (Community 707)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Stop(), catch(), Perpetuum.Accounting, Start(), foreach(), using(), Update()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, GetAll(), Perpetuum.Items.Templates, RobotTemplateReader, Get(), CreateRobotTemplateFromRecord(), if()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, RemoveFriend(), foreach(), Perpetuum.Services.Social, GetFriendSocialState(), GetFriends(), SetFriendSocialState(), ToDictionary()

### Community 710 - "Entity (Community 710)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, OnSessionAdded(), Add(), if(), GetByCharacter(), GetByAccount(), Stop(), SessionManager()

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, Perpetuum, CheckArguments(), if(), foreach(), Command(), ToString()

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Start(), Perpetuum.Services.Sessions, SessionCountWriter(), Update(), Stop()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, SetPrimaryUpdateDelay(), SetLock(), BuildPath(), CombatDroneAI(), if(), while(), UpdatePrimaryTarget()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, ToCharacters(), SendEndProgressBar(), foreach(), Perpetuum.Players.ExtensionMethods, SendStartProgressBar(), SendPacket()

### Community 720 - "Entity (Community 720)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, OnPresenceExpired(), Factory(), GetPresences(), LoadAll(), Update(), _presenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 649 - "Entity (Community 649)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, CollectTargetsFromAllGangMembers(), foreach(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally(), if(), SignalParticipationAsync(), MissionHandler()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, PerpetuumException(), using(), ItemShopBuy, HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, IProductionCostReader, GetProductionCostByED(), GetProductionCostModByED(), ProductionCostReader(), ProductionCost, Perpetuum.Services.ProductionEngine

### Community 713 - "Entity (Community 713)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), Perpetuum.RequestHandlers.Markets, if(), ActivityEvent(), HandleRequest(), MarketBuyItem()

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, using(), HandleRequest(), DockAll(), foreach(), catch(), Perpetuum.RequestHandlers

### Community 740 - "Entity (Community 740)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), ZonePlaceWall, HandleRequest(), if(), for(), Perpetuum.RequestHandlers.Zone

### Community 739 - "Entity (Community 739)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, using(), PerpetuumException(), if(), GateSetName, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 738 - "Entity (Community 738)"
Cohesion: 0.25
Nodes (8): Turret.cs, Perpetuum.Zones.NpcSystem, OnUpdate(), OnUnitEffectChanged(), AddLock(), AcceptVisitor(), OnEnterZone(), OnUnitTileChanged()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), Perpetuum.RequestHandlers.Corporations, CreateCorporationHangarStorage(), HandleRequest(), if(), using()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, PresenceConfigurationReader, Perpetuum.Zones.NpcSystem.Presences, GetAll(), Get(), CreatePresenceConfigurationFromRecord(), if()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), PerpetuumException(), if(), Perpetuum.RequestHandlers.Corporations, CorporationVoteCast, HandleRequest()

### Community 726 - "Entity (Community 726)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, using(), SparkSetDefault(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Sparks

### Community 672 - "Entity (Community 672)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, ReleaseMapping(), DeletePortMapAsync(), foreach(), catch(), CreatePortMapAsync(), RenewMappings(), RenewMapping()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, Perpetuum.RequestHandlers.FittingPreset, using(), HandleRequest(), foreach(), FittingPresetApply(), if()

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, PerpetuumException(), using(), if(), HandleRequest(), GangKick(), Perpetuum.RequestHandlers.Gangs

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, Perpetuum.RequestHandlers, using(), MineralScanResultDelete, foreach(), if(), HandleRequest()

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, SendSafeSpawnPoints(), AddSafeSpawnPoint(), if(), HandleRequest(), Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation(), return(), Perpetuum.Zones.Terrains.Terraforming.Operations, AcceptVisitor(), if(), ProduceDirection()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, RedeemableItemRedeem(), using(), if(), HandleRequest(), foreach(), Perpetuum.RequestHandlers

### Community 677 - "Entity (Community 677)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, if(), HandleRequest(), GetMissionLog(), RecordToMissionHistory(), Perpetuum.RequestHandlers.Missions, MissionLogList

### Community 805 - "Entity (Community 805)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), AcceptVisitor(), CreateSuccessBeam(), catch(), CreateInteractionBeam(), using(), Perpetuum.Services.MissionEngine.MissionStructures

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, SetOutpost(), BuildAndAddToZone(), if(), Perpetuum.Services.Relics, SAPRelic, PopRelic()

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, switch(), NpcsModule, Load(), if(), return(), Perpetuum.Bootstrapper.Modules

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, Log(), Format(), GetHistory(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger(), LogEventFormatter()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Stop(), Update(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceManager(), foreach(), Start()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, Perpetuum.Zones.Intrusion, IncrementPlayerScore(), AppendTopScoresToPacket(), ActiveHackingSAP(), AppendPlayerTopScoresToPacket(), OnModuleUse()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, SetValue(), Perpetuum.Zones.Terrains, CalculateSlope(), if(), OnAltitudeAreaUpdated(), OnAltitudeUpdated(), return()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.25
Nodes (8): Effect.cs, Perpetuum.Zones.Effects, AppendToStream(), OnTick(), EffectFactory(), EffectEventHandler(), ApplyTo(), Update()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, GetServerPosition(), DecorDescription, GetHomogeneousPosition(), FindQuaternionRotation(), FindQuaternionRotationAndMirror(), ToDictionary(), Perpetuum.Zones.Decors

### Community 777 - "Entity (Community 777)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Perpetuum.Services.MissionEngine.MissionStructures, Use(), GetUseResult(), CreateInteractionBeam(), CheckErrorAndOmitSwitchActive(), CanUseAndCheckError(), MissionSwitch()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, PerpetuumException(), using(), if(), HandleRequest(), GangDelete(), Perpetuum.RequestHandlers.Gangs

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, OptimalRangeProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers(), AddEffectModifier(), if()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, TcpConnectionEventHandler(), Send(), Receive(), Perpetuum.Network, Disconnect(), ITcpConnection

### Community 621 - "Entity (Community 621)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, SetupEffect(), if(), AddProperty(), CreateAndConfigureRcu(), Perpetuum.Modules, IndustrialRemoteControllerModule()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootSnapshot, NpcLootRow(), ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot

### Community 641 - "Entity (Community 641)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, foreach(), ProcessFirstDamage(), Perpetuum.Zones.DamageProcessors, CalculateKersValue(), CalculateAbsorbedDamage(), while(), TakeDamage()

### Community 634 - "Entity (Community 634)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, TeleportToAnotherZone(), if(), Factory(), DoTeleport(), DoTeleportAsync(), Perpetuum.Zones.Teleporting.Strategies

### Community 615 - "Entity (Community 615)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, IsInsured(), DeleteInsurance(), if(), DeleteAndInform(), InsuranceHelper(), SendInsuranceListToCharacter(), return()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestName(), LoadFromClone(), OnCategoryFlagsChanged(), BasicPanelViewModel(), Perpetuum.AdminTool.NewItem, OnDefinitionNameChanged(), SuggestDescriptionToken()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, AddSetMemberWindow(), if(), OnAddClick(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 831 - "Entity (Community 831)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, using(), foreach(), Perpetuum.Zones.Scanning.Scanners, CreateArtifactScanner(), BuildScanArtifactResultPacket(), Visit()

### Community 930 - "Entity (Community 930)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, GetAll(), CheckStanding(), UpdateGlobalPurchaseCount(), ItemShop(), PerpetuumException(), if()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, GetAll(), Delete(), FlockConfigurationRepository(), if(), GetAllByPresence(), cast()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), DebugInfo(), Exception(), Logger(), Perpetuum.Log, Error()

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), if(), Perpetuum.Zones.Teleporting, GetWorldTargets(), foreach()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, Build(), IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), WithStrategy()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, if(), HandleRequest(), PBSSetTerritoryVisibility

### Community 990 - "Entity (Community 990)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository, GetSetIdsForDefinition(), Init(), GetThresholds()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, UnlockSpark(), SparkHelper(), CreateUnlockedSparkFromRecord(), CreateSparksListMessage(), if(), SetSparkState()

### Community 868 - "Entity (Community 868)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, if(), Detonate(), Arm(), Perpetuum.Zones.Effects, IsArmed()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), SetAlive(), SetLoots(), PopRelic(), incrementLifeSpan(), if()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, InitializeComponent(), OnCancelClick(), Perpetuum.AdminTool.Views, OnAddClick(), AddKeyWindow()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, while(), VisitLiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, CompareTo(), VisitGravelLayer(), VisitOreLayer()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), ToDictionary(), SelectMany(), if(), Perpetuum.Zones.Teleporting

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, NpcBossInfoBuilder(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem, GetBossInfoByFlockID(), if()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, Perpetuum.Threading, Update(), while(), if(), fixed()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, HandleRequest(), if(), using(), IntrusionSetDefenseThreshold, Perpetuum.RequestHandlers.Intrusion

### Community 954 - "Entity (Community 954)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, ProximityProbe, GetNoticedUnits(), Perpetuum.Zones.ProximityProbes, AcceptVisitor(), OnUnitsFound(), UpdatePlayerVisibility()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, using(), if(), CorporationHangarSetAccess, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 986 - "Entity (Community 986)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckPvpState(), CheckActiveModules(), CheckCombatState(), CheckFieldTerminalRange(), CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, Refresh(), SeasonStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, LoadAsync(), foreach()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, PackagesView(), Perpetuum.AdminTool.Views, if(), InitializeComponent(), OnReloadClick()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), CharacterRename(), if(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, IZoneEffectHandler, AddEffect(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone()

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, Create(), TryUseStrategy(), IndustrialPrimaryLockSelectionStrategyBuilder(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, HandleRequest(), PerpetuumException(), ZoneDrawBlockingByEid(), Perpetuum.RequestHandlers.Zone, if()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, IsActivePresence(), SetActivePresence(), INpcPresence, Perpetuum.Zones.NpcSystem, DeactivatePresence()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, IsBlocked(), if(), for(), ClearPlantBlocking(), DamageToPlantOnArea(), IsPassable()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, SetParameter(), if(), Execute(), DbQuery(), foreach(), ExecuteHelper()

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator(), ArtifactLootItems(), GenerateLoot(), Perpetuum.Zones.Artifacts.Generators.Loot, if()

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, Perpetuum.EntityFramework, Position(), ToGenxyString(), return(), EntityDefaultOptions()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, TryParseAdminCommand(), CommandDelegate(), Perpetuum.Services.Channels.ChatCommands, IsAdmin(), IsAdminCommand(), commandMethod()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, if(), foreach(), NeuralyzerModule(), OnAction()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, using(), if(), Perpetuum.RequestHandlers, ProximityProbeRegisterSet(), HandleRequest()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, OnStateChanged(), Perpetuum.Host, HostStateService, catch(), if()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, KioskInfo, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, PerpetuumException()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, using(), Perpetuum.RequestHandlers.Production, ProductionLineSetRounds(), HandleRequest(), if()

### Community 839 - "Entity (Community 839)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, Perpetuum.AdminTool.Views, PwdBox_PasswordChanged(), LoginWindow(), InitializeComponent(), if()

### Community 838 - "Entity (Community 838)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, ChannelCreateForTerminals(), Perpetuum.RequestHandlers.Channels, HandleRequest(), foreach(), if()

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, lock(), if(), EventListenerService(), catch(), PublishMessage(), NotifyListeners()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, HandleRequest(), GangInvite(), if(), Perpetuum.RequestHandlers.Gangs, PerpetuumException()

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, if(), Perpetuum.RequestHandlers.Zone, PerpetuumException(), FieldTerminalInfo, HandleRequest()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, foreach(), SettingsLoader(), Perpetuum.Common, LoadSettingsFromFile(), if()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ValidateStep1(), if(), ActivityTypeOption(), OnPropertyChanged(), ScoringModeOption(), foreach()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationDropRoles, if()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, PopulateModulePicks(), while(), RobotTemplateSlotViewModel(), CategoryFlagsMask(), OnModuleDefinitionChanged(), Perpetuum.AdminTool.ViewModels

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, NodeUnlocked(), GetUnlockedNodes(), Perpetuum.Services.TechTree, CachedTechTreeService(), AddInfoToDictionary()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneGetZoneObjectDebugInfo(), if(), PerpetuumException()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, Perpetuum.Groups.Corporations.Applications, GetAllByCharacter(), DeleteFromDb(), Converter, Convert(), InsertToDb()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, if(), HandleRequest(), catch(), CharacterCheckNick(), Perpetuum.RequestHandlers.Characters

### Community 841 - "Entity (Community 841)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), ProximityProbeRemove, if(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, if(), foreach(), GetInvite(), Perpetuum.Groups.Gangs, RemoveInvitesByGang()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, Update(), Perpetuum.Groups.Gangs, if(), ForceRemove(), GangInviteInfo()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, HandleRequest(), if(), AccountConfirmEmail(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), Perpetuum.IO, MoveLayerFile(), CreatePath(), CreateLayerPath()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, AnalyseReceivedResponse(), Open.Nat.Discovery, Receive(), Search(), ISearcher

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, HandleRequest(), TryGetRobotFromZone(), Perpetuum.RequestHandlers, foreach(), using(), switch()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, LoadAsync(), ShowPackagesPanel(), NewSeason(), NavigateToSeason(), OnPropertyChanged(), catch()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), Update(), ToHunterRetreatAI(), ToHunterSelfDestructAI(), ToHunterPatrolAI()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.Intrusion, IntrusionSAPGetItemInfo, HandleRequest()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, if(), HandleRequest(), AccountOpenCreate(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 844 - "Entity (Community 844)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), Perpetuum.Services.MissionEngine.MissionStructures, if(), GetKioskInfo(), AcceptVisitor()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint, HandleRequest(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, using(), SendSafeSpawnPoints()

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): Module.cs, if(), Module(), foreach(), OnUpdateProperty(), AddProperty(), ApplyRobotPropertyModifiers()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, Perpetuum.Groups.Gangs, Stop(), RemoveInvite(), OnGangDisbanded(), GetInvites(), foreach()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint, HandleRequest(), AddSafeSpawnPoint(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, foreach(), CleanupAllAttackers(), SpreadAggro(), UpdateAggro(), NpcReinforcementSpawner(), if()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetAccessLevel(), Get(), IAccountRepository, Perpetuum.Accounting, GetBySteamId()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, if(), ProductionRemoveFacility(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, Perpetuum.Reactive, _onNext(), _onError(), _onCompleted(), AnonymousObserver()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach(), MarketFlush(), using()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, InitializeComponent(), OnCancelClick(), OnCreateClick(), NewEntityWindow(), Perpetuum.AdminTool.Views

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, ProductionInsuranceBuy(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production, using()

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, SetupEffect(), OnApplyingEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor(), AddProperty(), CanApplyEffect()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), if(), Perpetuum.Zones.NpcSystem.Presences, foreach(), SelectRandomFlockByPresence()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, if(), Perpetuum.Zones.NpcSystem.Reinforcements, ToString(), GetAllActivePresences(), GetActivePresence(), HasActivePresence()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, if(), ExpireWave(), DoBeams(), DoSpawning(), CheckReinforcements(), OnSpawning()

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, return(), HandleRequest(), Perpetuum.RequestHandlers, GetDefinitionConfigUnits(), GetDefinitionConfigDict()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, if(), HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, AcceptVisitor(), DoTerraform(), Prepare(), TerrainDegradeOperation(), Perpetuum.Zones.Terrains.Terraforming

### Community 837 - "Entity (Community 837)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, AddGenerator(), CompositeArtifactGenerator(), GenerateArtifacts(), foreach()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Update(), Insert(), Delete(), DefaultZoneUnitRepository()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, HandleRequest(), if(), CorporationHangarPayRent, using(), Perpetuum.RequestHandlers.Corporations

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, SetupEffect(), HunterRemoteControllerModule(), Perpetuum.Modules, AddProperty(), CreateAndConfigureRcu()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, SetSourceTeleport(), SetSourceZone(), SetTargetZone(), TeleportDescriptionBuilder(), SetType(), SetTargetTeleport()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), Delete(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Update()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule(), CreateDeployableItem(), Perpetuum.Zones.LootContainers, Perpetuum.Services.Looting

### Community 843 - "Entity (Community 843)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, Perpetuum.Items, Repair(), foreach(), Visit(), ItemRepairer

### Community 846 - "Entity (Community 846)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, if(), AccountBan(), HandleRequest(), PerpetuumException()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Perpetuum.Zones, ZoneStorage, GetNameByZoneId(), Get()

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, GetNpcLootInfos(), GetFlockLootInfos(), GetIntrusionLootInfos(), ILootService, Perpetuum.Services.Looting

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, RobotTemplateDelete(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateListWhenTransactionCompleted(), HandleRequest(), using()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifactInfo(), GetArtifacts(), IArtifactReader, Perpetuum.Zones.Artifacts.Repositories, GetArtifactLoots()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, AddOrRefreshExisting(), AwardPseudoThreats(), Update(), Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, if()

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, CreateFlockConfigurationBuilder(), LoadFlocks(), for(), _flockConfigurationBuilderFactory(), DirectPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, MarketGetInfo, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets, catch()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, Perpetuum.Zones.Effects, OnTick(), if(), SetCorePerTick(), CoTEffect

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, if(), HandleRequest(), MissionReset(), Perpetuum.RequestHandlers.Missions, using()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException(), ZoneNpcFlockSet()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, if(), HandleRequest(), AccountUnban(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), Perpetuum.Zones.Artifacts.Repositories, values(), ZoneArtifactRepository(), DeleteArtifact()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, CreateCollector(), IsVisible(), InsertAveragePrice(), Perpetuum.Services.MarketEngine, GetAveragePriceByMarket(), GetBaseEid()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, UnitHelper(), if(), return(), DockingBaseHelper(), CreateUnit(), GetAllPublicDockingBases()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow(), OnCancelClick(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, if(), foreach(), DeleteAllRegistered(), CorporationDocument(), CorporationDocumentConfig(), ToDictionary()

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, RespecToken, PerpetuumException(), Perpetuum.Items, if(), Activate()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, AcceptVisitor(), if(), ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, LevelTerraformingOperation()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, RemoveAmmo(), Perpetuum.RequestHandlers, if(), using(), HandleRequest()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), NormalFlock(), if(), CreateMemberInZone(), RespawnAllDeadNpcs(), Log()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), using(), if(), CleanEnvironmentWithMirrorAndTurns(), foreach(), DrawEnvironmentWithMirrorAndTurns()

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, OnFirstLoaded(), if(), InitializeComponent(), AutoMarketView(), Perpetuum.AdminTool.Views

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, Perpetuum.Zones.NpcSystem.AI, Update(), ToHomeAI(), ToAggressorAI(), FillModuleActivators(), Enter()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Update(), Stop(), Perpetuum.Threading.Process, Start(), IProcess

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, Perpetuum.Modules.EffectModules, ShieldHardenerModule(), UpdateAllProperties(), GetProperties(), CreateEffect()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, SetHomeRange(), Factory(), action(), FromDictionary(), Perpetuum.Zones.NpcSystem.Flocks, WithIDGenerator()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, using(), Perpetuum.RequestHandlers.Extensions, if(), HandleRequest(), ExtensionBuyEpBoost()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, if(), Perpetuum.RequestHandlers.Characters, foreach(), CharacterGetProfiles(), HandleRequest()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, EconomyInsuranceView(), InitializeComponent(), Perpetuum.AdminTool.Views, if(), OnLoaded()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, Perpetuum.Zones.PBS, GetMaxRegisteredCount(), CharactersRegisterHelper(), GetRegisteredCharacters(), ReloadRegistration()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, Perpetuum.Zones.NpcSystem.AI, ProcessNpcThreats(), Visit(), if(), BodyPullThreatHelper()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Perpetuum.Services.ProductionEngine, Factory(), for(), Init(), ToDictionary(), WriteToSql()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, AcceptVisitor(), Perpetuum.Modules, ArmorRepairModule(), UpdateProperty(), ArmorRepairerBaseModule(), AddProperty()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, ItemShopList(), Perpetuum.RequestHandlers, HandleRequest(), if(), PerpetuumException()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, TranslationRow, OnPropertyChanged(), if(), HasValue(), Perpetuum.AdminTool.Translations

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, _calculator(), Calculate(), Perpetuum.PathFinders, HeuristicCalculator(), Heuristic()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, IsMatchingWithItem(), Perpetuum.Services.ProductionEngine.ResearchKits, RandomResearchKit(), if(), GetCalibrationDefaults()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, HandleRequest(), if(), SparkTeleportDelete(), Perpetuum.RequestHandlers.Sparks, using()

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), using()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, CalculateCorePerTick(), AddProperty(), StealthModule()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnError(), Perpetuum.Modules, ModifyValueByReactorRadiation(), AddProperty(), AcceptVisitor(), OnAction()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostPrototyper, OutpostRefinery, OutpostResearchLab, OutpostMill, OutpostRepair, Perpetuum.Services.ProductionEngine

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), OnReloadClick(), Perpetuum.AdminTool.Views, InitializeComponent(), PresenceFlocksWindow()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor(), ModifyCycleTime(), IntrusionScannerAmmo()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), foreach()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, SaveAs(), if(), CopyToClipboard(), ExportScriptViewModel()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, Perpetuum.RequestHandlers.Zone, PerpetuumException(), if(), ZoneDecorSet, HandleRequest()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, TriggeredMissionStart(), GetFinishedAndLastMissions(), PerpetuumException(), if(), SelectAndStartRandomMission(), SelectAndStartConfigMission()

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, if(), Create(), Dispose(), AnonymousDisposable(), Perpetuum.Threading

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, if(), using(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, HandleRequest()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, catch(), foreach(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDrawAllDecors

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, MiningLogEntry, Factory(), EnqueueMiningLog(), Update(), while(), Perpetuum.Zones

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, if(), Log(), PerpetuumException(), Perpetuum.Common.Loggers, BuildCommand()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, EntityAttributeFlags(), Perpetuum.ExportedTypes, return(), SetFlag(), HasFlag()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, Perpetuum.RequestHandlers.Corporations, PerpetuumException(), CorporationSearch, if(), HandleRequest()

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), where(), Perpetuum.Services.HighScores, HighScoreService, GetCharacterHighScores(), GetHighScores()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetDelete, using()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, OnTick(), Perpetuum.Zones.Effects, InvulnerableEffect, if(), OnRemoved()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, if(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetStandingLimit, HandleRequest()

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, catch(), ReloadAsync(), PresenceFlocksViewModel(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, if(), Pack(), foreach(), ItemPacker, PerpetuumException(), Perpetuum.Items

### Community 861 - "Entity (Community 861)"
Cohesion: 0.29
Nodes (7): Trade.cs, GetItems(), SendFinishCommand(), Factory(), Perpetuum.Services.Trading, TransferItems(), SetOffer()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, foreach(), HandleRequest(), if(), ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone

### Community 919 - "Entity (Community 919)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, VisitMobileTeleport(), Perpetuum.Zones.Teleporting, VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), VisitTeleport()

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, AddProperty(), Initialize(), Perpetuum.Items, ServerWideEpBooster, Activate()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, IThreatManager, Perpetuum.Zones.NpcSystem.ThreatManaging, Remove(), Clear(), Contains()

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, Perpetuum.Modules.EffectModules, SetupEffect(), if(), AcceptVisitor(), ArmorHardenerModule

### Community 910 - "Entity (Community 910)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, Perpetuum.Zones.Intrusion, IncrementNpcScore(), IncrementPlayerScore(), OnDamageTaken(), OnTakeOver(), foreach()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, CoreFromEnergyWell(), ToDictionary(), Perpetuum.Zones.PBS.Reactors, PBSActiveObjectAction(), FeedWithItems(), GetDebugInfo()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, TryGetValue(), CopyTo(), Perpetuum.Collections, Contains(), Clear(), ContainsKey()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, Perpetuum.RequestHandlers, using(), ForceDock, HandleRequest(), ForceDockAdmin()

### Community 903 - "Entity (Community 903)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, if(), HasDuplicatePointTypes(), foreach(), RemoveTechTreeRow(), RemoveEnablerExtension(), RemoveResearchCost()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, GetUnlockedNodes(), NodeUnlocked(), ITechTreeService, Perpetuum.Services.TechTree, AddInfoToDictionary()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, GetTrade(), AddTrade(), ClearTrade(), Perpetuum.Services.Trading

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, GetAltitude(), for(), CylinderIntersection(), LOSResult, Perpetuum.Zones, LineOfSight()

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, Create(), CombatPrimaryLockSelectionStrategySelector(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategyBuilder()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, HandleRequest(), PollAnswer, Perpetuum.RequestHandlers, if(), using()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, MissionDeliver(), if(), using(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, PassiveHackingSAP(), if(), foreach(), CheckPlayersInRange(), CheckInactivePlayers(), UpdatePlayerScores()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, Perpetuum.Services.Sparks.Teleports, GetAllByCharacter(), ISparkTeleportRepository, GetCommon(), GetAllByDockingBase()

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, if(), GangRepository(), foreach(), PerpetuumException(), InsertMember(), NotImplementedException()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, Perpetuum.AdminTool.Views, OnBackClick(), SeasonDetailView(), InitializeComponent(), while()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Socials, using(), SocialDeleteFriend

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Perpetuum.Zones.Locking.Locks, TerrainLock(), if(), AcceptVisitor(), Equals()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), NpcDeleteSafeSpawnPoint, SendSafeSpawnPoints(), using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, if(), HandleRequest(), ProductionInProgressCorporation(), Perpetuum.RequestHandlers.Production, foreach()

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), await(), EconomyNicFlowView(), OnFirstLoaded(), Perpetuum.AdminTool.Views

### Community 981 - "Entity (Community 981)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, if(), foreach(), RebuildPickItems(), RefreshFilter(), catch(), OnPropertyChanged()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, GetAll(), UpdateActive(), Perpetuum.Zones.Teleporting, ITeleportDescriptionRepository, Insert()

### Community 916 - "Entity (Community 916)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, InitializeMaterialLists(), OnSelectedPackageChanged(), OnTargetDefinitionIdChanged(), Perpetuum.AdminTool.Seasons, OnActivityTypeChanged(), OnSelectedEquipmentSetChanged()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, foreach(), DiscordIntegrationMessage(), if(), ChannelManager(), UpdateChannel(), LeaveChannel()

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, for(), ToDictionary(), Perpetuum.Services.Relay, if(), GoodiePack

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Of(), Perpetuum.AdminTool.Editing, OfNullableInt(), Identifier(), OfNullableLong()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, GetPlayerOrThrow(), GetPlayer(), ToPlayerOrGetOwnerPlayer(), SendMessageToPlayers(), Perpetuum.Zones, GetCharacters()

### Community 890 - "Entity (Community 890)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, ToString(), return(), IsBetween(), GetHashCode(), FromDelta(), Perpetuum

### Community 891 - "Entity (Community 891)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, Perpetuum.Services.TechTree, GetPrices(), GetGroupInfos(), GetNodes(), TechTreeInfoService

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Perpetuum.Services.RiftSystem, if(), OnRiftRemovedFromZone(), Update(), RiftSpawnPositionFinder(), while()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, PlaceOneType(), SendDrawFunctionFinished(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), GenerateRandomPointsOnly()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, CalculateBufferOffset(), return(), if(), ExecuteTerraforming(), DisplaySlopesFromBuffer(), FillBufferWithCurrentAltitude()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, using(), HandleRequest(), foreach(), TechTreeResearch, Perpetuum.RequestHandlers.TechTree

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, Perpetuum.Modules, OnGathererMaterial(), GathererModule(), CalculateEp(), if()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), AppSettingsStore, Load(), Perpetuum.AdminTool.Settings, Save()

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, if(), for(), foreach(), CreateTerrainDataFilename(), while(), LayerFileIO()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, Perpetuum.Zones.Environments, ListEnvironmentDescriptions(), SampleEnvironment(), IEnvironmentHandler, CollectEnvironmentFromPosition()

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, using(), NpcPlaceSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), HandleRequest()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), Perpetuum, TryCreate(), if(), Factory

### Community 888 - "Entity (Community 888)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, TimerList, foreach(), Add(), Update(), Perpetuum.Timers

### Community 998 - "Entity (Community 998)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), HandleRequest(), if(), Perpetuum.RequestHandlers, BaseGetMyItems()

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, GetCharacterIDs(), foreach(), ToCharacter(), if(), Perpetuum.Accounting.Characters

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, using(), PBSRenameNode, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, Perpetuum.Modules, ModifyValueByReactorRadiation(), AddProperty(), AcceptVisitor(), OnAction(), OnError()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): LandMine.cs, OnDead(), GetThis(), if(), IsDetected(), CheckDeploymentAndThrow(), UpdateVisibility()

### Community 975 - "Entity (Community 975)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator(), CreateIntIDGenerator(), IntIDGenerator(), CreateLongIDGenerator()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.29
Nodes (7): IState.cs, _onEnter(), Perpetuum.StateMachines, _onUpdate(), _onExit(), IState, Create()

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, foreach(), ReadMissionInProgressByRecord(), switch(), if(), for(), FindMyStructure()

### Community 936 - "Entity (Community 936)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, Clear(), Contains(), IIndustrialValueManager, Remove()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel(), MatchesFilter(), OnFilterChanged(), Perpetuum.AdminTool.ViewModels, if()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, FirearmWeaponModule(), AddProperty(), CheckAccuracy(), Perpetuum.Modules.Weapons, GetDamageBuilder()

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), AccountGet(), if(), PerpetuumException()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, UpdateHighScore(), Perpetuum.Services.HighScores, IHighScoreService, GetCharacterHighScores(), GetHighScores()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, TakeTransportAssignment(), TransportAssignmentTake, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, InsertToDb(), FromRecord(), if(), Perpetuum.Services.MissionEngine.Missions, MissionResolveInfo

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, ToRetreatCombatDroneAI(), Update(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, UpdateHostile(), Exit()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, if(), Subscribe(), Update(), Perpetuum.Services.Daytime, OnSubscribe(), GetCurrentDayTime()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, ExpiringPBSDockingBase(), if(), SendMailStatusAsync(), using(), OnFirst(), BuildStatusMessage()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), if(), Perpetuum, action(), for()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Message(), Perpetuum, ToString(), ToBytes(), Parse()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, if(), Check(), Argument(), PerpetuumException(), Perpetuum

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, CreatePresence(), GetPresences(), Perpetuum.Zones.NpcSystem.Presences, AddPresence(), IPresenceManager

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, PopRelic(), ArenaRelic, if(), Perpetuum.Services.Relics.Relics, SetAlive()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, if(), Perpetuum.Services.Looting, foreach(), AddMany(), AddWithStack()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, DnsAddresses(), Open.Nat.Utils, IIPAddressesProvider, UnicastAddresses(), GatewayAddresses()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, DoHarvesting(), if(), catch(), LargeHarvesterModule(), Perpetuum.Modules, CreateBeam()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone, ZoneSetReinforceCounter

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, Perpetuum.RequestHandlers.Zone, ZoneItemShopList, if(), PerpetuumException(), HandleRequest()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), if(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, HandleRequest()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, catch(), foreach(), UpnpSearcher(), Exception(), Discover(), if()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, if(), GetEnumDictionary(), foreach(), DistanceConstants, Perpetuum.Zones

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, _onCommit(), InDoubt(), Prepare(), Perpetuum.Data, Commit(), Rollback()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, if(), OnAction(), ConsumeAmmo(), CoreBoosterModule()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Standings, ForceFactionStandings()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, CreateSapAttackersSpawn(), CreateFromRecord(), SapAttackersRepository, SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 913 - "Entity (Community 913)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, Update(), Factory(), EnqueueHarvestLog(), HarvestLogEntry, Perpetuum.Zones, while()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, MissionFlush(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Missions, using()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CharacterWizardData(), CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters, LoadCwData(), HandleRequest()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, if(), using(), CorporationInviteReply(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, foreach(), return(), GetInsurancePrice(), InsuraceFacility(), InsuranceBuy(), if()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, WithStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), CombatPrimaryLockSelectionStrategySelector(), Build(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), using(), ZoneForceDeconstruct, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, RemoveInvite(), GetInvites(), AddInvite(), IGangInviteService, Perpetuum.Groups.Gangs

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), for(), if(), ZoneRestoreOriginalGamma

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), if(), DefaultZoneUnitReader(), foreach()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), ToGuardCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToAttackCombatDroneAI()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, foreach(), Perpetuum.RequestHandlers.Zone, catch(), HandleRequest(), ZoneDrawDecorEnvByDef

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, switch(), BaseListFacilities()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Min(), DivideTicks(), Divide(), Max(), Average(), Perpetuum

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, Perpetuum.AdminTool.Views, OnAddClick(), InitializeComponent(), AddTemplateRelationRowWindow(), OnCancelClick()

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, if(), PerpetuumException(), Perpetuum.RequestHandlers.AdminTools, AccountDelete(), HandleRequest()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, NewTemplateWindow(), Perpetuum.AdminTool.Views, OnCreateClick(), OnCancelClick(), InitializeComponent()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, Perpetuum.RequestHandlers.Missions, MissionStart(), if(), HandleRequest(), using()

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, Perpetuum.Modules.EffectModules, AcceptVisitor(), CanApplyEffect(), OnError(), OnApplyingEffect(), SetupEffect()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, InitializeComponent(), OnOkClick(), AttributeFlagsPickerWindow(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, SocialBlockFriend, HandleRequest(), if(), Perpetuum.RequestHandlers.Socials, using()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, Perpetuum.RequestHandlers, GetMyKillReports, HandleRequest(), switch(), return()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, Factory(), GetAveragePrice(), GetDefaultPrice(), GetAverageWorldPriceByComponents(), Perpetuum.Items, LoadPrices()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, using(), HandleRequest(), CharacterDelete(), Perpetuum.RequestHandlers.Characters, if()

### Community 963 - "Entity (Community 963)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithTargetPosition(), WithSourcePosition(), WithDuration(), WithPosition(), BeamBuilder(), if()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, if(), OnSpawned(), OnPresenceExpired(), foreach(), OnUpdate(), Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, if(), using(), HandleRequest(), ProductionLineStart(), Perpetuum.RequestHandlers.Production

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, HandleRequest(), RobotTemplateRequestHandler(), SendRobotTemplateListWhenTransactionCompleted(), Perpetuum.RequestHandlers.RobotTemplates, SendRobotTemplateList()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, if(), values(), Perpetuum.Groups.Corporations, BuildCommand(), CorporationTransactionLogger

### Community 945 - "Entity (Community 945)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, PBSArmorRepairerNode(), EnergyStateFactory(), ActiveEnergyState(), foreach(), if(), WarmUpEnergyState()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnNameChanged(), OnItemCountChanged(), OnPropertyChanged()

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow(), OnConfirmClick(), OnCancelClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 952 - "Entity (Community 952)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, GetConstructionAmmoLootOnDead(), GetConstructionAmmoLootOnDeconstruct(), ComputeAmountOnDeconstruct(), ComputeAmountOnDead(), GetByTargetDefinition()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, SendAllPresetsToCharacter(), using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetSave()

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), Perpetuum.RequestHandlers, PerpetuumException(), LoadAccount(), if()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), if()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), Generate(), foreach(), GetInfos(), Perpetuum.Services.Looting

### Community 979 - "Entity (Community 979)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Perpetuum.AdminTool.Editing, ChangeQueue, AddNewEntityName(), Add(), Clear()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, CorporationDocumentOpen, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), foreach()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, Advance_SimpleTarget(), WriteSuccessLog(), AdvanceTarget_WithQuantity(), MissionTargetInProgress(), PerpetuumException(), if()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), if(), GetProfitingOwner(), Perpetuum.Services.MarketEngine, ProfitingOwnerSelector

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, Perpetuum.AdminTool.Common, EnumIntConverter, ConvertBack(), Convert(), if()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, Get(), Perpetuum.Robots.Fitting, Insert(), GetAll(), CharacterFittingPresetRepository()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, foreach(), Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationSetMembersNeutral()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionMergeResearchKitsMulti(), using()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionRepair()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, InsertArtifact(), DeleteArtifact(), TrainingZoneArtifactRepository, Perpetuum.Zones.Artifacts.Repositories

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, HandleRequest(), ProductionHistory, Perpetuum.RequestHandlers.Production, if()

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, for(), HandleRequest(), ZoneCopyGroundType()

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, Perpetuum.RequestHandlers, HandleRequest(), ChangeModule(), using()

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, CreateFromDictionary(), ToDictionary(), OnValidate(), Perpetuum.Items.Templates, OnBuild()

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, fixed(), SetKeepAlive(), catch(), Perpetuum.Network

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, FindNextRoamingPosition(), IRoamingPathFinder, FindSpawnPosition()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionUnrepairItem, using()

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), RequestStarterRobot

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, MissionAdminListAll(), foreach(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), RebuildSlots(), LoadFromGenxy(), if(), PopulatePicks()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, using(), InvokeAsync(), SoapClient(), GetWebResponse(), if()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem, HandleRequest(), using(), Perpetuum.RequestHandlers.Intrusion

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, LoadAggregateFieldsAsync(), LoadMembersAsync(), LoadAllSetsAsync(), LoadThresholdsAsync(), Perpetuum.AdminTool.EquipmentSets

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_RandomMissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionStructureTarget(), Visit_MissionTarget(), Visit_MissionTargetProduction()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, MailMoveToFolder, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzoneRoamingPresence(), InterzonePresence(), OnPresenceExpired(), if(), OnFlockRemoved()

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, ProductionInsuranceDelete(), if(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, ExtensionReader(), if(), GetEnablerExtensions(), GetAllRaceExtensions(), GetCharacterDefaultExtensions()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, if(), UpdateControlInfoWithinRange(), using(), for(), ProcessCircleHardEdge()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, LayerAreaUpdated(), LayerUpdated(), Perpetuum.Zones.Terrains, INotifyLayerUpdated

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, EpForActivityDailyLog, foreach(), HandleRequest()

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using(), ExtensionFreeLockedEp()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionEnabler(), HandleRequest(), foreach()

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), GetNews

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, switch(), ItemPropertyModifier(), Create(), Modify(), if()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, GetMarketState(), MarketStateRequestHandler(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, GrowingNPCBasePresence(), WithinRangeOfNPCBase(), InitStateMachine(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, Visit(), OnMineralScanned(), Perpetuum.Zones.Scanning.Scanners, if()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, CorporationVoteDelete, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), using(), TransportAssignmentRetrieve

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentCancel

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, OneTileScannerAmmo, if(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, TrackedMail, toDictionary(), if(), Perpetuum.Services.Mail

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, TileScannerAmmo(), AcceptVisitor(), if(), Perpetuum.Zones.Scanning.Ammos

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Multiply(), ToString(), Threat(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.33
Nodes (6): Behavior.cs, AggressiveBehavior(), RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors, Create(), switch()

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, Log(), CompositeLogger(), foreach()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, SetComponents(), foreach(), CollectComponentsFromMission(), RandomCalibrationProgram(), if()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, HandleRequest(), MineralScanResultUploadFromItem, using(), Perpetuum.RequestHandlers

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, UnlockedSpark(), Perpetuum.Services.Sparks, ToDictionary(), if()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, Reprocessor(), RealMaxSlotsPerCharacter(), if(), ReprocessQuery(), CollectReprocessSession()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, CreateFromRecord(), NotImplementedException(), SparkTeleportRepository(), PerpetuumException(), if()

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), return(), if(), InitMedicine(), WallHealerDeployer()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, MarketTaxChange, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, ToDictionary(), Activate(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, foreach(), MarketCleanUp(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, using(), MarketInsertStats, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, GetPlayer(), IZoneManager, Perpetuum.Zones, TryGetPlayer(), ZoneManager

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, AdminCommandData, Perpetuum.Services.Channels.ChatCommands, CommandArgs(), Create()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationPayOut, using()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, catch(), Perpetuum.Threading.Process, if(), Stop(), Start()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers, while()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), Build(), WreckBeamBuilder(), Perpetuum.Units

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), GetExtensionHistory(), ExtensionHistory()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences, GetAll(), Get(), IPresenceConfigurationReader

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, return(), GetHashCode(), Perpetuum, FromLength(), ToString()

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Enter(), InactiveAI(), ToInactiveAI(), Perpetuum.Zones.NpcSystem.AI

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, foreach(), Perpetuum.Zones.Teleporting, StrongholdTeleportTargetHelper(), GetStrongholdTargets()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), Perpetuum.Zones.Training, TrainingKillSwitch, if()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, SendAllPresetsToCharacter(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), FittingPresetList

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, ZoneFillGroundTypeRandom, PickRandom(), Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled(), HandleRequest()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo, if()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone, ZoneSampleDecorEnvironment

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnAmountChanged(), OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Standings, StandingList()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, TurretAI(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter(), ToActiveAI()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), Perpetuum.RequestHandlers.Production, ProductionCPRGForge(), HandleRequest()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, GetTeleportDescriptions(), AcceptVisitor(), Perpetuum.Zones.Teleporting, ToDictionary(), Activate()

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, LoadCloneExtendedAsync(), for(), IN(), LoadAsync(), Perpetuum.AdminTool.NewItem

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, DiscordIntegrationHandler(), if(), HandleMessage()

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, using(), if(), Dispose(), EPBonusEventService(), Init()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, OnError(), AcceptVisitor(), OnAction(), AddProperty(), Perpetuum.Modules

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), FindClosestWalkable(), GetRandomPos(), Perpetuum.Zones.Finders.PositionFinders, CheckResult()

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangCreate(), using()

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, Format(), _formater(), Perpetuum.Log.Formatters, DelegateLogEventFormatter()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, if(), HandleMessage(), AffectOutpostStability(), Perpetuum.Services.EventServices.EventProcessors

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, foreach(), CreatePresence(), AddPresence(), if(), PresenceManager()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, AddProperty(), DetectionModule(), Perpetuum.Modules.EffectModules, SetupEffect()

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionLineCalibrate()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, DoRefresh(), Update(), ArtifactRefresher, Perpetuum.Services

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, With(), Build(), SetID(), FlockConfigurationBuilder(), WithDefinition()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, CanRefresh(), OnOrderTypeFilterChanged(), foreach(), ApplyFilter(), if()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, Perpetuum.Zones.Terrains, ITerrain, GetLayerByType(), GetMaterialLayer()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), using(), TrashItems, Perpetuum.RequestHandlers

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, foreach(), GenerateTerritoryDictionary(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, ToEscortCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI(), Update()

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, catch(), DecorHandler(), if(), return(), SetDecor()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), MissionStartFromZone()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, Convert(), ConvertBack(), Perpetuum.AdminTool.Common

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, using(), SelectActiveRobot(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, Init(), ProductionDecalibration(), ProductionComponent(), ItemResearchLevelFilter(), Perpetuum.Services.ProductionEngine

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, Perpetuum.RequestHandlers.Mails, MailUsedFolders, HandleRequest(), if()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, Perpetuum.Items, randomQuantity(), GetHashCode(), ToDictionary(), ToString()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, Perpetuum.RequestHandlers.Corporations, CorporationCeoTakeOverStatus(), HandleRequest(), if()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), CorporationDeleteApplication

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationDeleteMyApplication, if(), HandleRequest()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, foreach(), AddSetMemberViewModel(), OnFilterTextChanged(), MatchesFilter(), Perpetuum.AdminTool.ViewModels

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSubmit(), if(), HandleRequest()

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, if(), Perpetuum.Services.RiftSystem.StrongholdRifts, foreach(), return(), Update()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, LoadMaterials(), GetMaterialInfo(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, Perpetuum.Items, IPropertyModifierCollection, TryGetPropertyModifier(), GetPropertyModifier()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), GoodiePackRedeem()

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Gift(), Open(), Perpetuum.Items

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), Perpetuum.RequestHandlers.Production, using(), HandleRequest()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, if(), OnRequipUnit(), DamageProcessor(), ProcessDamage(), lock()

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, GetInfos(), Generate(), NullLootGenerator

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, ToString(), StabilityBonusThreshold(), ToDictionary(), Perpetuum.Zones.Intrusion

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, if(), CanDeploy(), AreaBombDeployer(), Perpetuum.Deployers

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, AddProperty(), SetupEffect(), GangModule(), Perpetuum.Modules

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.33
Nodes (6): Wallet.cs, Perpetuum.Wallets, OnCommited(), GetBalance(), Wallet(), ToString()

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, HandleRequest(), RemoveMissionStructure, Perpetuum.RequestHandlers.Zone.MissionRequests, using()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), Perpetuum.Zones, FindContainerOrThrow(), foreach(), ZoneExtensions

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDrawBeam

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, CorporationDocumentCreate, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, if(), BuildCommand(), CharacterTransactionLogger

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Perpetuum.Zones.Beams, IBeamService, Add(), Clear()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, GetAll(), CorporationFittingPresetRepository(), Get(), Perpetuum.Robots.Fitting

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), catch(), GetStaticZoneEffects()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneRemoveByDefinition

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, foreach(), catch(), TryAdd(), if(), OnPropertyChanged()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinModerate()

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, PriceCalculator(), ItemPriceHelper(), Visit(), if(), foreach()

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, CharacterSearch, HandleRequest(), Perpetuum.RequestHandlers.Characters, if()

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), DelegateLogger(), Log(), Perpetuum.Log.Loggers

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, if(), CharacterIsOnline(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, return(), PlantRule(), CheckConsistency(), GetBlockingHeight(), ToString()

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, Perpetuum.Modules.Terraforming, using(), ConsumeAmmo(), OnAction(), CreateBeam()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, InverseBoolConverter, Convert(), ConvertBack(), Perpetuum.AdminTool.Common

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, SlopeLayer(), for(), CheckSlope(), UpdateSlopeByArea(), UpdateSlope()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, HandleRequest(), CorporationHangarLogSet, Perpetuum.RequestHandlers.Corporations, using()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using(), CorporationHangarSetName

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, if(), for(), Perpetuum.Zones.Terrains, IsValidPosition()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, ProductionInProgressHandler(), HandleRequest(), if(), Perpetuum.RequestHandlers.Production

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, PollGet, if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, foreach(), IsInAssignment(), PrintDebug(), GetLootItems(), if()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, using(), CorporationVoteSetTopic, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), Perpetuum.Converters, DelegateConverter(), _converter()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, ErrorPacketBuilder(), Packet(), Build()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, IsDefinitionDynamic(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), GetDynamicTemplateDefinition(), CheckTargetForForgeAndThrowIfFailed()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, LoadAveragePrice(), if(), Perpetuum.Services.MarketEngine, MarketAveragePriceEntry()

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), WriteLog(), ContainerLogger(), AddLogEntry(), if()

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ToDictionary(), Perpetuum.Accounting, Account, ForceConfirmEmail()

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, Perpetuum.RequestHandlers.Zone, ZoneClearLayer, switch(), HandleRequest()

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, Perpetuum.Services.TechTree, CachedTechTreeInfoService(), GetNodes(), GetGroupInfos()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, using(), Perpetuum.RequestHandlers.Zone, JumpAnywhere(), HandleRequest()

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), ZoneSOS(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, AddEffectModifier(), Perpetuum.Modules.ModuleProperties, IsRelated(), CalculateValue(), foreach()

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, Perpetuum.Zones.Effects, Build(), if(), EffectPacketBuilder()

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Get(), Perpetuum.Services.ExtensionService, ICharacterExtensions, Remove()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, return(), if(), foreach(), CheckAllowedTypesForAddAndThrowIfFailed(), HasAccess()

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), GetRifts

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, HandleRequest(), if(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, OnAction(), Perpetuum.Modules.EffectModules, OnStateChanged(), AcceptVisitor(), CanApplyEffect()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), IArtifactRepository, Perpetuum.Zones.Artifacts.Repositories, DeleteArtifact()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, Update(), ToHunterRetreatAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), ToHunterPatrolAI()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, ApplyEffectModifiers(), switch(), GetValueByPlantType(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), ITechTreeInfoService, GetNodes()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, AddProperty(), ApplyMiningAmountModifier(), CalculateValue(), TryGetMiningAmmoModifier(), Perpetuum.Modules

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, switch(), Perpetuum.Containers, IContainerAccessChecker, Create(), CheckDockedState()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneClearWalls

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetContainersWithItems(), GetOrThrow(), Container, Perpetuum.Containers, return()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, SendSafeSpawnPoints(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint, HandleRequest()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, RequestInfiniteBox, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEvent, TransactionLogEventBuilder(), Builder(), Perpetuum.Common.Loggers.Transaction

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), CheckCombatState(), CheckFieldTerminalRange(), CheckPvpState()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, GetLootItemBuilder(), ArtifactLoot(), Perpetuum.Zones.Artifacts

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToAll(), Channel(), GetMember(), if(), SendToOne()

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, NpcLootRepository(), LoadAllAsync(), while()

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, AccountCreate(), if(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Update(), Start(), AddInvite(), if(), GangInviteService()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetGameTimeMessage(), Perpetuum.Services.EventServices.EventProcessors, GetEffect(), HandleMessage(), TryGetWeatherMessage()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, RemoveFromContainer(), CreateTargetItem(), CheckGlobalLimit(), Perpetuum.Services.ItemShop, ToDictionary()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), ToRetreatCombatDroneAI(), Enter(), ToEscortCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), HandleRequest(), if(), Perpetuum.RequestHandlers.Channels

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, HandleRequest(), BaseGetInfo(), if(), Perpetuum.RequestHandlers

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, using(), BaseSelect, HandleRequest(), Perpetuum.RequestHandlers

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, Perpetuum.Services.Weather, _onNext(), WeatherEventListener(), WeatherMonitor()

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), WarmUpenergyState(), if(), ActiveEnergyState(), EnergyStateFactory()

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, using(), HandleRequest(), AddNews, Perpetuum.RequestHandlers

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, DeliverMissionByRequest(), DeliverSingleMission(), PerpetuumException(), GenerateDeliveryHelpers(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, ExtensionReset, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, Perpetuum.Robots, RobotSetup(), foreach(), if()

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, HandleRequest(), ProductionGetCPRGFromLine(), Perpetuum.RequestHandlers.Production, using()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, HandleRequest(), MissionAbort(), Perpetuum.RequestHandlers.Missions, using()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSSetConnectionWeight, HandleRequest()

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, LoadAggregateInfos(), Perpetuum.RequestHandlers, HandleRequest(), GetAggregateFields()

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Start(), Perpetuum.Zones.Movements, NullMovement, Update()

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, if(), ArtifactScannerAmmo(), AcceptVisitor(), Perpetuum.Zones.Scanning.Ammos

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, lock(), HandleRequest(), Perpetuum.RequestHandlers.Trades, TradeRetractOffer()

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentGiveUp, using(), HandleRequest()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentSubmit

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterSetAvatar, HandleRequest()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, foreach(), Perpetuum, Clear(), HandleRemovedCacheItem(), DateTimeOffset()

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, LazyLookup(), Contains(), GetEnumerator(), Perpetuum.Collections

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralLayerVisitor, LayerVisitor, VisitLiquidLayer(), VisitGravelLayer()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, Perpetuum.Zones.Scanning.Scanners, Factory(), Scanner(), OnMineralScanned()

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, if(), IsNullOrEmpty(), Perpetuum, foreach()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, ProductionCancel(), using(), HandleRequest()

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), ProximityProbeSetName()

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeStart(), using(), HandleRequest()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.33
Nodes (6): Zone.cs, MeasureUpdate(), if(), UpdateSessions(), UpdateUnits(), foreach()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Zone, ZoneMakeGotoXY()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, if(), switch(), CanUse(), GenxyException(), PerpetuumException()

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, MissionArtifactGenerator(), if(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, Perpetuum.AdminTool.Npc, LoadByPresenceAsync(), FlockLoad, FlockSummary, LoadAllAsync()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, HandleRequest(), MassMailOpen, using(), Perpetuum.RequestHandlers.Mails

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, ApplyFieldEffect(), if(), FieldEccmEffectGenerator(), GetTargetsByPosition(), AddProperty()

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, Perpetuum.Zones.Beams, if(), GetBeamByDefinition(), GetBeamDelay()

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionScaleComponentsAmount(), using()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), HandleRequest(), if(), Perpetuum.RequestHandlers.Missions

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Grid, CalculateGridSize(), Size(), Perpetuum.Collections.Spatial

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, CachedRobotTemplateReader(), RobotTemplatesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, for(), Perpetuum.Collections.Spatial, foreach(), while(), Query()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, GetCredit(), SetCredit()

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, Perpetuum.Timers, IsPassed(), if(), GlobalTimer()

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand(), using(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), Perpetuum.RequestHandlers.Corporations, foreach(), HandleRequest()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSiteSetEffectBonus, using()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Enter(), Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, using(), PBSBreakConnection, HandleRequest()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, using(), Perpetuum.RequestHandlers.Intrusion, IntrusionUpgradeFacility, HandleRequest()

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, HandleRequest(), ProductionSpawnCPRG, Perpetuum.RequestHandlers.Production, using()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, GetRandomPosition(), Ground(), Perpetuum, Point(), GetCenter()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): Guard.cs, ArgumentNullException(), IsTrue(), Open.Nat.Utils, IsNotNull(), IsInRange()

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Visit(), ItemUnpacker, Unpack(), Perpetuum.Items

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, Tag(), ITaggable, GetTagger(), Perpetuum.Units

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, using(), OnPBSStopFacility(), catch(), OnPBSStartFacility(), Perpetuum.Services.ProductionEngine.Facilities

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): Observer.cs, Dispose(), Perpetuum.Reactive, OnError(), Subscribe(), Observer

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, Artifact(), GetArtifacts(), TrainingZoneArtifactReader

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, using(), EquipAmmo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, CheckResult(), GetRandomPos(), RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), RedeemableItemActivate()

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, ItemCountOnZone()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, HandleRequest(), MassMailDelete, using(), Perpetuum.RequestHandlers.Mails

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, IRelayStateService, ConfigOnlyAllowAdmins(), SendStateToClient(), Perpetuum.Services.Relay

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, PseudoThreat(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, RefreshThreat()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, if(), CharacterTransferCredit, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionCategoryList(), LoadExtensionCategories()

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, return(), if(), GetNames(), for(), ToEnumerable()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CreateDeployableItem(), Perpetuum.Deployers, CanDeploy(), PerpetuumException(), if()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, AddReader(), CompositeArtifactReader(), GetArtifacts()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), Perpetuum.RequestHandlers.Missions, MissionAdminTake(), HandleRequest()

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, while(), return(), Perpetuum.Data, ToEnumerable()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, CharacterSetNote, Perpetuum.RequestHandlers.Characters, HandleRequest(), if()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, GetByPresence(), RandomFlockReader, Init(), Perpetuum.Zones.NpcSystem.Presences

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), Perpetuum.Units.DockingBases, Visit(), UndockSpawnPositionSelector

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, EnableSelfTeleport(), if(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), IBlobHandler, UpdateBlob(), Perpetuum.Zones.Blobs

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, HandleRequest(), PBSGetReimburseInfo, Perpetuum.RequestHandlers, SendReimburseInfo()

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, HandleOffensivePVPCheck(), BuildScanResultPacket(), ItemScannerModule(), ScanItems()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, Perpetuum.RequestHandlers.Production, using(), ProductionLineDelete(), HandleRequest()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, using(), HandleRequest(), RedeemableItemList(), Perpetuum.RequestHandlers

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), ProductionResearch(), Perpetuum.RequestHandlers.Production, using()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, GiftOpen()

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, TechTreeGetLogs, if(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GetFinishedAndLastMissions(), GenerateRandomMissionOptions(), GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), return(), foreach(), PBSEnergyWell(), if()

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), Dock, using()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationDocumentUpdateBody

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, IsAllNotIdle(), FindNextRoamingPosition(), Update(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, ToDictionary(), Artifact(), ToString(), Perpetuum.Zones.Artifacts

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, if(), HandleRequest(), Perpetuum.RequestHandlers, Ping

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, for(), if(), WriteHexInteger(), WriteChar(), GenxyWriter()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, if(), AlarmSwitch(), OnPeriodOver(), foreach(), RegisteredPlayer()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, SetRobotTint, HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Update(), Perpetuum.Services.ExtensionService

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), OnSummonSuccess(), Perpetuum.Zones.NpcSystem, NpcEgg

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, GetAllRewards(), TrainingRewardRepository(), Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneDecorLock

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), DefaultPropertyModifierReader, GetByDefinition(), Perpetuum.Items

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionMySitesLog, if(), HandleRequest()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, ParseAdminCommand(), AdminCommandRouter(), if(), WriteLogToDb(), TryInvokeCommand()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, CorporationSetColor, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, return(), GetValue(), GetAltitude(), IAltitudeLayer, Perpetuum.Zones.Terrains

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, IUpdateableLayer, CopyAreaToByteArray(), CopyFromStreamToArea(), Perpetuum.Zones.Terrains

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, if(), Perpetuum.Services.Social, SocialService, GetCharacterSocial()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, DefaultSystemContainer, return(), Perpetuum.Containers.SystemContainers, Create()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, AcceptVisitor(), DirectionalScannerAmmo, if()

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, while(), Generate(), Build(), Perpetuum.Zones.Terrains, IsPassable()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, Perpetuum.Host.Requests, IRequestHandler, HandleRequest(), RequestHandlerProfiler()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, EntityFactory(), if(), Perpetuum.EntityFramework, Create()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, HandleRequest(), MailDelete, using(), Perpetuum.RequestHandlers.Mails

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, MailOpen, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, using(), catch(), Init(), if(), RecalculatePricesAndRenewOrders()

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, OnCharacterLogin(), ISeasonService, RecordActivity(), Perpetuum.Services.Seasons

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, using(), MassMailSend

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, Build(), foreach(), Perpetuum.Units, UnitPropertiesUpdatePacketBuilder()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): StackTo.cs, HandleRequest(), foreach(), catch(), StackTo, Perpetuum.RequestHandlers

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, AnonymousBuilder(), Perpetuum.Builders, Build(), builder()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), Perpetuum.Services.Sparks, SparkExtensionsReader

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootGenerator(), if(), GetLootItemBuilder(), RelicLoot(), RelicLootItems()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, PBSFeedItemsHander, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, if(), GetById(), CustomRiftConfig(), Destination(), CustomRiftConfigReader()

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, TransportAssignmentDeliver, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, RobotTemplateBuild(), using(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, AddToDictionary(), OnSave(), OnConnectionCreated(), Init(), Perpetuum.Zones.PBS.ProductionNodes

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, GateDeployer(), Deploy(), CheckBlockingAndThrow(), Perpetuum.Zones.Gates

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, ValidateMessage(), Perpetuum.Services.EventServices.EventProcessors, return(), TryGetValidPosition(), HandleMessage()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, GetHashCode(), CompareTo(), Perpetuum.Zones.NpcSystem.AI, Node()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), SentryTurretIdleAI(), ToAggressorAI()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, DirectPresenceConfiguration(), Perpetuum.Zones.NpcSystem.Presences, PresenceConfiguration(), ToString()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), Kill(), IsHostile(), EjectCargo(), IndustrialTurret()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, Perpetuum.AdminTool, if(), Shutdown(), OnStartup()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, Perpetuum.RequestHandlers.Corporations, CorporationMyStandings(), HandleRequest(), if()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Perpetuum.Zones.NpcSystem.AI, Exit(), Update(), ReturnToHomePosition(), ToAggressorAI()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete(), Perpetuum.RequestHandlers.Zone, HandleRequest(), using()

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, Perpetuum.Zones.Terrains.Materials, ToItem(), MaterialInfo, ItemInfo()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, PBSConnection(), WriteLog(), GetHashCode(), AddWeight(), if()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward, Build(), if()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, ToDictionary(), Perpetuum.Items.Templates, Validate(), Create(), Build()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, Perpetuum.Zones.Teleporting.Strategies, ITeleportStrategyFactories, DoTeleport(), ITeleportStrategy

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, Perpetuum.RequestHandlers.Standings, ForceStanding(), HandleRequest(), using()

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, Perpetuum.AdminTool.Templates, RobotTemplateRelationRepository(), while(), LoadAllAsync()

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, OnCloseClick(), ExportScriptWindow(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, CorporationForceInfo, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, if(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, ValidateMissionObjectLocations(), foreach()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, Perpetuum, LogExceptions(), catch(), if()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationCreate(), HandleRequest(), foreach()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), HandleRequest(), if(), Perpetuum.RequestHandlers.Missions

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, GetZoneConfigDictionary(), Perpetuum.RequestHandlers, GetZoneInfo(), HandleRequest()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, using(), MineralScanResultCreateItem, Perpetuum.RequestHandlers, HandleRequest()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, using(), CorporationRename(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Log(), Perpetuum.Log.Loggers, switch(), ColoredConsoleLogger()

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, CharacterNickHistory, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Characters

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, Perpetuum.Items.Helpers, LoadItem(), if(), LoadItemOrThrow(), PerpetuumException()

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, DestructionSAP(), GetWinnerCorporationEid(), if(), AppendTopScoresToPacket(), OnDead()

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, Perpetuum.RequestHandlers.RobotTemplates, RobotTemplateList(), SendRobotTemplateList(), HandleRequest()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, Perpetuum.Services.Standing, GetStandingForDefaultAlliances(), GetStandingForDefaultCorporations(), SendStandingToDefaultAlliances(), GetStanding()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, if(), AutoMarketRepository(), while(), using(), new()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Perpetuum.Zones.RemoteControl, RemoteControlledUnit, Initialize(), AddProperty()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), CorporationVoteStart, Perpetuum.RequestHandlers.Corporations, using()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, HandleRequest(), ZoneNpcFlockSetParameter, Perpetuum.RequestHandlers.Zone, if()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionTest(), using()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocess()

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotUpdate

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), SignOut

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Factory(), HandleCorporationCommand(), switch(), Perpetuum.Groups.Corporations, GetOrAddCorporation()

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangInfo(), if()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, HandleRequest(), CharacterSettingsGet, if(), Perpetuum.RequestHandlers.Characters

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), ConnectionSettings, if(), Perpetuum.AdminTool.Settings

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Update(), Perpetuum.StateMachines, ChangeState(), FiniteStateMachine

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, Perpetuum.Robots.Fitting, Delete(), Insert(), if(), Update()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, if(), ZoneKillNPlants, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, INpcReinforcementsRepository, Perpetuum.Zones.NpcSystem.Reinforcements, CreateOreNPCSpawn(), CreateNpcBossAddSpawn()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, PvpRiftSpawnPositionFinder(), PveRiftSpawnPositionFinder(), FindSpawnPosition(), SpawnRift(), RiftManager()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, PBSObjectSaver(), if(), Update(), Perpetuum.Zones.PBS

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, HandleRequest(), SendReimburseInfo(), Perpetuum.RequestHandlers, if()

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarLogClear, HandleRequest()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), DrillerModule(), DoExtractMinerals(), foreach(), CheckEnablerEffect()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), ToDictionary(), Perpetuum.EntityFramework, DefinitionConfig()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, UpdateVisibility(), GetVisibleUnits(), GetThis(), if(), CreateInfoDictionaryForProximityProbe()

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), PBSSetEffect, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, ToDictionary(), ToString(), Perpetuum.Services.Social, FriendInfo()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, Perpetuum.Items, Activate(), CalibrationCapsuleRecord(), CalibrationProgramCapsule()

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, HandleRequest(), GetIntrusionSiteInfo, Perpetuum.RequestHandlers.Intrusion, if()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), Perpetuum.AdminTool.ViewModels, Translate(), CanRefresh(), AutoMarketStatisticsViewModel()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarFolderSectionDelete(), using()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty(), CalculateValue(), Perpetuum.Zones.Locking.UnitProperties, if()

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, StopProcess(), if(), ProcessManager(), catch(), foreach()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, HandleRequest(), ChannelCreate(), using(), Perpetuum.RequestHandlers.Channels

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, Perpetuum.RequestHandlers, TransferData(), if(), HandleRequest()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, MailDeleteFolder, HandleRequest(), using(), Perpetuum.RequestHandlers.Mails

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, VolunteerCEO, ToString(), ToDictionary(), Perpetuum.Groups.Corporations

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToString(), Perpetuum.Services.ExtensionService, ToDictionary(), ExtensionInfo()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, foreach(), HandleRequest(), ZoneDisplayMissionRandomPoints(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Visit(), UseItemVisitor(), Perpetuum.RequestHandlers.Zone, if()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, foreach(), Update(), Perpetuum.Groups.Corporations, VolunteerCEOProcessor()

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, AddProperty(), GetTargetsByPosition(), ApplyFieldEffect(), FieldReactorStabilizerEffectGenerator(), if()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, CachedRobotTemplateReader(), Perpetuum.Items.Templates, GetAll(), Init()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, GetPlayerKiller(), GetMessage(), NpcMessage()

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, HandleRequest(), UpdateNews, using(), Perpetuum.RequestHandlers

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdated(), OnUpdating(), OnAreaUpdated(), Layer(), for()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.33
Nodes (6): SessionID.cs, ToString(), int(), Perpetuum.Services.Sessions, GetHashCode(), if()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, if(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, PlayerMoveCheckQueue(), PlayerMoveChecker(), catch(), if(), Dispose()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, ICharacterCreditService, GetCredit(), SetCredit(), Perpetuum.Accounting.Characters

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, MissionSpotPlace, using(), HandleRequest()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationDocumentTransfer

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObjectAction(), PBSActiveObject(), LazyInitCycleTime(), OnUpdate(), Perpetuum.Zones.PBS

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, HandleRequest(), CorporationHangarFolderSectionCreate(), using(), Perpetuum.RequestHandlers.Corporations

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, LoadAutoMarketRowsAsync(), while(), LoadCategoryRowsAsync(), var(), Perpetuum.AdminTool.Economy

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, HandleRequest(), CharacterList(), foreach(), Perpetuum.RequestHandlers.Characters

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, Perpetuum.Containers, if(), AcceptVisitor(), LimitedBoxContainer

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, ZoneSampleEnvironment, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, Perpetuum.Services.Relay, ServerInfoService(), Update(), if()

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationTransfer

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, Perpetuum.Services.Mail, ToSimpleDictionary(), ToDetailedDictionary(), MassMail

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, HandleRequest(), StackSelection, using(), Perpetuum.RequestHandlers

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToGatheringIndustrialDroneAI(), Update(), ToRetreatIndustrialDroneAI(), Enter()

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Enter(), ToRetreatIndustrialDroneAI(), Update(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, ToEscortIndustrialDroneAI()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, using(), Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneItemShopBuy

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentList

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, foreach(), if(), SetPauseInFacility(), NotifyClient()

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, GetAccountsWithCharacters(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, HandleRequest(), foreach(), using(), Perpetuum.RequestHandlers.Markets

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, return(), Perpetuum, for()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, Perpetuum.Services.MissionEngine, TestOne(), for(), catch()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, SystemInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Update(), if(), Reset(), Perpetuum.Timers

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, HarvestPlant(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Perpetuum.Services.Looting, Roll(), PinToString()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, HandleRequest(), CorporationRoleHistory(), Perpetuum.RequestHandlers.Corporations

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationInfoFlushCache

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, HandleRequest(), ChannelMyList(), Perpetuum.RequestHandlers.Channels

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldReactorStabilizerEffectGeneratorDeployer()

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), ZoneDecorAdd(), Perpetuum.RequestHandlers.Zone

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Stop(), Perpetuum.Host, if()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages, GetMessage()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem(), FieldStealthEffectGeneratorDeployer()

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, Perpetuum.RequestHandlers.Channels, ChannelTalk(), HandleRequest()

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, GetNextPresence(), for(), NpcReinforcements(), NotImplementedException()

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.40
Nodes (5): Turret.cs, IsHostile(), if(), LockHostile(), Turret()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, CleanExpiredThreats(), foreach(), lock(), PseudoThreatManager()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, Perpetuum.Zones, UseItem(), IUsableItem

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, ICoreRecharger, RechargeCore()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, ToDictionary(), Perpetuum.Services.Standing

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, ChannelGetBannedMembers(), HandleRequest()

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, HandleRequest(), MarketListFacilities()

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), NeutralBehavior(), PassiveBehavior(), Behavior()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionRefineQuery()

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, HandleRequest(), Perpetuum.RequestHandlers, Quit

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, ZoneGetBuildings, HandleRequest()

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationLogHistory

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListApplications

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, CombatDrone(), IsHostile(), IsCommandBotPrimaryLock(), if()

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.40
Nodes (5): IntRange.cs, return(), Perpetuum, if(), GetHashCode()

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, Build(), foreach(), Create()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Stop(), Update(), Factory()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, ToBytes(), Perpetuum, IMessage

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationMemberRoleHistory()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, ChannelSetPassword(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, EPBonusEvent(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionLearntList

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, GetJoinChannelData(), foreach()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, HandleRequest(), ProductionLineList(), Perpetuum.RequestHandlers.Production

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneListPresences

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, BuildRoots(), while(), Perpetuum.AdminTool.Entities, if()

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, IDynamicProperty, Clear(), Perpetuum.EntityFramework

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, Perpetuum, foreach(), if()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage(), ToXml()

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, ChannelTypesModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSetBlockTrades

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), AlarmStart

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), CharactersOnline()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRent, HandleRequest()

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarClose()

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, FlockConfiguration(), Perpetuum.Zones.NpcSystem.Flocks, ToString()

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, ILogEventFormatter, Format(), Perpetuum.Log

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest(), YellowPagesGet()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, GetRandom(), WeightedCollection, Add()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, RelayOpen(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, HandleRequest(), CorporationDocumentRegisterList, Perpetuum.RequestHandlers.Corporations

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, HandleRequest(), TransportAssignmentLog, Perpetuum.RequestHandlers.TransportAssignments

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, Perpetuum.Items.Templates, DeleteByID(), IRobotTemplateRepository

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, SiegeHackModule(), Perpetuum.Modules, OnAction()

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, CreateAndConfigureRcu(), SetupEffect(), if()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, TechTreeInfo(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), Perpetuum.Modules.EffectModules, SetupEffect(), AcceptVisitor()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, return(), Perpetuum.AdminTool.Data, catch()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, foreach(), if(), GiveExtensionPointsToAccounts(), InformAffectedCharacters()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, GetAvailablePoints(), AddAvailablePointsToDictionary(), UpdatePoints()

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), Perpetuum.Zones.NpcSystem, if()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, Perpetuum.Zones.PBS, CreateDeployableItem(), PBSDeployer()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, if(), Factory(), Collect()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkList()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, if(), SetWithAbsoluteExpiration(), Set(), return()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, foreach(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, Perpetuum.RequestHandlers.Characters, CharacterTransactionHistory, HandleRequest()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, HandleRequest(), CharacterListNpcDeath, Perpetuum.RequestHandlers.Characters

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), CharacterSetCredit, Perpetuum.RequestHandlers.Characters

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterClearHomeBase

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), GetCommands, Perpetuum.RequestHandlers

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, BaseGetOwnershipInfo

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), CorporationAlias(), Perpetuum.Groups.Corporations

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, Perpetuum.RequestHandlers, CharacterCorporationHistory, HandleRequest()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetMemberRole()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, HandleRequest(), CorporationBulletinEntry(), Perpetuum.RequestHandlers.Corporations

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorArmorMaxProperty()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, MailList, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, Perpetuum.RequestHandlers.Mails, MassMailList, HandleRequest()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer(), Perpetuum.Zones.FieldEffectGenerators, CreateDeployableItem()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, Perpetuum.RequestHandlers, HandleRequest(), AllianceGetMyInfo

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), Perpetuum.Services.Weather, getWeatherState(), CreateUpdatePacket()

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, HandleRequest(), ZoneSwitchDegrade, Perpetuum.RequestHandlers.Zone

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, ZoneNpcFlockNew(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, PbsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, RequestHandlersModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), if(), CheckAccess(), ContainerAccessChecker()

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, LoadSeasonUsageAsync(), Perpetuum.AdminTool.Packages, LoadPackageItemsAsync(), LoadAllPackagesAsync()

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, foreach(), switch(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty(), Perpetuum.Modules.ModuleProperties

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, if(), return(), Perpetuum

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IIDGenerator

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, WriteMiningLogToSql(), MiningLogHandler(), if(), foreach()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, GameTimeObserver(), Perpetuum.Services.Daytime, OnNext()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, foreach(), GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, HandleRequest(), ZoneCreateGarder, Perpetuum.RequestHandlers.Zone

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, Log(), BufferedLogger(), Dispose()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, ConsoleLogger(), Log(), Perpetuum.Log.Loggers

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, GetLayerByType(), GetMaterialLayer(), Terrain

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), Extension(), using()

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, ServerInfoSet(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, ChannelList(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, MailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, ChannelGlobalMute, HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, MissionListRunning(), HandleRequest()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, SetStatus(), if(), foreach(), catch()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, ServerShutDownState(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, Perpetuum.RequestHandlers, SetMaxUserCount(), HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownCancel()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, Perpetuum.IDGenerators, GetNextID(), IntIDGenerator()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, Perpetuum.RequestHandlers, MtProductPriceList(), HandleRequest()

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionFacilityOnOff()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Perpetuum, IFinder, Find()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Request, Perpetuum.Host.Requests

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, Perpetuum.RequestHandlers, NewsCategory(), HandleRequest()

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), CalculateValue(), Perpetuum.Items

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, HandleRequest(), ZoneCancelEnterQueue, Perpetuum.RequestHandlers.Zone

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, Perpetuum.Zones, GetGangMembersByGangId(), GetAlliedTurretsByPlayers(), foreach()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, ChangeSessionPassword(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), EffectsModule

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, MissionsModule, Load()

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, if(), foreach(), catch(), OnIsLoadingChanged()

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Scan(), IArtifactScanner, Perpetuum.Zones.Artifacts.Scanners

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, ZoneEnvironmentHandler(), for(), CollectEnvironmentFromPosition(), if()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, Perpetuum.Services.ProductionEngine, ToString(), ProductionRefreshInfo

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), Perpetuum.Zones.Terrains.Materials.Minerals, OreLayer()

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap(), DisplaySpots()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, GetAllByCorporation(), ToDictionary(), ConvertTo(), CorporationApplication()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, Perpetuum.RequestHandlers.Characters, CharacterDeselect(), HandleRequest()

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, OnPropertyChanging(), CalculateValue(), CalculateArmorByPercentage(), Perpetuum.Units.UnitProperties

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), ArmorMaxProperty(), Perpetuum.Units.UnitProperties

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, DrawEntriesOnBitmap(), if(), foreach(), DrawAllTargetsOnZone()

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyMoneySupplyViewModel(), CanRefresh(), RefreshAsync()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Execute(), Perpetuum.Zones.Terrains, ILayerAction

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), ItemSupply(), GetSuppliedItem(), foreach()

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetPointParameters(), HandleRequest()

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, if(), foreach(), ContainsZone(), GetZone()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, EffectModule(), OnApplyingEffect(), if(), SetupEffect()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, HandleRequest(), CorporationHangarRentPrice, Perpetuum.RequestHandlers.Corporations

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, IRequest, IZoneRequest, Perpetuum.Host.Requests

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, MarketGetState(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, Perpetuum.RequestHandlers.Missions, MissionListAgents(), HandleRequest()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), ProductionGetInsurance, Perpetuum.RequestHandlers.Production

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialGetMyList

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, if(), catch(), TryAdd(), OnPropertyChanged()

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, FilterWhoBlockedMe(), Perpetuum.Services.Social, SendOnlineStateToFriends()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Perpetuum.EntityFramework, IEntityVisitor, Visit()

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, ISocialService, GetCharacterSocial(), Perpetuum.Services.Social

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI, InitSelector(), Update()

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, InitSelector(), Perpetuum.Zones.NpcSystem.AI, SentryTurretCombatAI()

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, SparkTeleportList()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, HandleRequest(), Perpetuum.RequestHandlers.Socials, SocialFriendRequest, switch()

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), using(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionPrerequireList()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), AccountList(), Perpetuum.RequestHandlers

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, CheckParentRobotAndThrowIfFailed(), if(), SendUpdateToOwner(), CheckParentRobot()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, Perpetuum.RequestHandlers, HandleRequest(), GetDistances

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, AccountGetTransactionHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, IPBSEventHandler, HandlePBSEvent()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Load(), SeasonModule, Perpetuum.Bootstrapper.Modules

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, TagHelper, Perpetuum.Units, if()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, Perpetuum.RequestHandlers, HandleRequest(), AccountEpForActivityHistory()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGeneratorFactory, Create()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, if(), Open.Nat.Upnp, UpnpNatDeviceInfo()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, if(), Perpetuum.AdminTool.NewRobot, LoadChassisBonusesAsync(), RobotTemplateRelationData()

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, ZoneNpcFlockKill, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, ModuloBasedSelector(), GetNext(), Perpetuum.Selectors

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnDispose(), OnCompleted(), OnNext()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, ChannelKick(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinStart()

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationApply()

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.TechTree, using()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Build(), Perpetuum.Units, UnitUpdatePacketBuilder()

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), IArtifactLootGenerator

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.40
Nodes (5): Mill.cs, foreach(), if(), EndMassProduction(), return()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, BlobEmitterUnit, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, PropertyModifierCollection(), Perpetuum.Items.Extensions, Combine()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Activate(), Perpetuum.Items, EPBoost

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, CreateSapAttackersSpawn(), ISapAttackersRepository, Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, ToDictionary(), SafeSpawnPoint

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ItemResearchLevel, ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, RawSqlChange(), Perpetuum.AdminTool.Editing, ToSql()

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, IDiscordPinStateRepository, Upsert(), Perpetuum.Services.EventServices

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, Perpetuum.RequestHandlers.Characters, _characterFactory(), CreateNewCharacter(), HandleRequest()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, FreshNewsCount, HandleRequest(), Perpetuum.RequestHandlers

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), CorporationBulletinList(), Perpetuum.RequestHandlers.Corporations

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, CorporationBulletinDelete(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), GetStandingForDefaultAlliances()

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, Perpetuum.RequestHandlers.Markets, MarketItemList(), HandleRequest()

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, HandleRequest(), ProductionGetCPRGFromLineQuery(), Perpetuum.RequestHandlers.Production

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), Perpetuum, CombineHashCodes()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, HandleRequest(), AllianceRoleHistory, Perpetuum.RequestHandlers

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, Perpetuum.RequestHandlers, HandleRequest(), ZoneSelfDestruct()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.40
Nodes (5): Trade.cs, foreach(), if(), TransferCredit(), Trade()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetNote

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, ToDictionary(), EffectInfo()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), MissionGetSupply

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, if(), SendStateToClient(), ConfigOnlyAllowAdmins(), Perpetuum.Services.Relay

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, Perpetuum.AdminTool.Common, BindingProxy, CreateInstanceCore()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, PBSEventArgs(), NodeAttackedEventArgs(), Perpetuum.Zones.PBS

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, ToXml(), GetSpecificPortMappingEntryRequestMessage(), Open.Nat.Upnp.Messages.Requests

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, GetNode(), ResponseMessageBase(), Open.Nat.Upnp

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, Open.Nat.Upnp.Messages.Responses, GetExternalIPAddressResponseMessage(), if()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, HandleRequest(), Perpetuum.RequestHandlers, PBSGetLog

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDown()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState, HandleRequest()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerMessage

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, SendInfoToCorporation(), HandleRequest(), Perpetuum.RequestHandlers.TechTree

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, Perpetuum.AdminTool.Editing, ComputeChanges(), StringEqualsNullSafe(), ComputeDeleteChanges()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, if(), EconomyRepository(), return(), using()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), ICorePumpHandler, Perpetuum.Zones.PBS, AddToDictionary()

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, ChannelSetTopic(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Build(), Robot, Perpetuum.Robots, GetOrThrow()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, Build(), RawSqlChange(), StripPartRefKeys()

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, Perpetuum.Services.Sparks, ISparkExtensionsReader, GetAllBySparkID()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, OnTargetScanned(), GetProbability(), if(), OnAction()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), SpecimenProcessingSAP(), if(), SendProgressToPlayer()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, SaveMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute()

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry(), ToXml()

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage, ToXml()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), Perpetuum.Zones.Intrusion, ToString()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, ZoneMoveUnit(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, CorporationCancelLeave(), HandleRequest()

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), IUnitVisibility

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, Perpetuum.RequestHandlers.Gangs, using(), HandleRequest(), PerpetuumException()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), ItemCount(), Perpetuum.RequestHandlers

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), IntrusionSetPauseTime

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, Update(), Perpetuum.Services.ExtensionService, CleanUpPayingCustomersService

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, Perpetuum.RequestHandlers.Extensions, using(), foreach(), HandleRequest()

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), SpawnPortalMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, HandleRequest(), GetIntrusionPublicLog, Perpetuum.RequestHandlers.Intrusion

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, ToDictionary(), PunchBag, Perpetuum.Zones.PunchBags

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, Perpetuum.Zones.ProximityProbes, CreateDeployableItem(), ProximityProbeDeployer()

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, DoStrictDefinitionFlocks(), CreateAndAddFlock(), if(), DoSelectNpcsFromPool()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), if(), AddProperty(), ExplosionRadiusProperty()

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneServerMessage

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneSetQueueLength

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.40
Nodes (5): Hostile.cs, return(), AddThreat(), CompareTo(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnPropertyChanged(), TotalOut(), foreach(), OnIsLoadingChanged()

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, Perpetuum.RequestHandlers.AdminTools, ServerInfoGet(), HandleRequest()

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, IEquipmentSetBonusCalculator, Compute()

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetItem(), SetInvolvedCorporation(), SetContainer(), SetCorporation()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, Build(), Perpetuum.Zones.Beams, BeamPacketBuilder()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, HandleRequest(), GetIntrusionLog(), Perpetuum.RequestHandlers.Intrusion

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, ProductionCPRGInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketSetState()

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, return(), if(), Node(), NormalRoamingPathFinder()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, CorporationVoteList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Commands(), Perpetuum, GetCommandByText()

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), catch(), if(), Node()

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, Perpetuum.AdminTool.NewRobot, LoadFromClone(), RobotTemplateRelationData()

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), foreach(), if(), OnRemoved()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, if(), WriteHarvestLogToSql(), foreach(), HarvestLogHandler()

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, BuildCommand(), Perpetuum.Accounting, EpForActivityLogger

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), PerpetuumException(), if(), GetAll()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, ChannelBan(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, Perpetuum.Groups.Alliances, ToDictionary(), AllianceDescription

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Exit(), Enter(), AnonymousState()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, AllianceGetDefaults(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, if(), return(), GetByLevel(), BuildConstructionAmmoLoot()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, SendPackets(), foreach(), Perpetuum.Zones

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, HandleRequest(), ProximityProbeList(), Perpetuum.RequestHandlers

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, HandleRequest(), ProductionFacilityDescription(), Perpetuum.RequestHandlers.Production

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationMember

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, Perpetuum.RequestHandlers, HandleRequest(), RelayClose()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetMyItems()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailNewCount

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, GetMyHighScores(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, CreateAndConfigureRcu(), if(), Perpetuum.Modules, SetupEffect()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, WriteRobotPrices(), IMarketRobotPriceWriter

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), Perpetuum.Collections.Spatial, ToString()

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, QuadTreeItem(), Perpetuum.Collections.Spatial, Remove()

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), FleeAI(), foreach(), if()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, OnAction(), AcceptVisitor(), Perpetuum.Modules, AddProperty()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), ToInactiveAI(), Exit(), WriteLog()

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, ChannelListAll(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, CompareTo(), AddIndustrialValue(), return(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, HandleRequest(), CorporationNameHistory, Perpetuum.RequestHandlers.Corporations

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, FeedWithItems(), Perpetuum.Zones.PBS.EffectNodes, PBSMiningTower

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), Perpetuum.RequestHandlers, HandleRequest(), LoadAccount()

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, using(), HandleRequest_old(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, ZoneUpdateStructure, HandleRequest(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, GetSetIdsForDefinition(), Perpetuum.Robots.EquipmentSets, Init(), GetThresholds()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, CharacterSetHomeBase, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, Perpetuum.RequestHandlers, GetEnums, HandleRequest()

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, IBuilder, Build(), Perpetuum.Builders

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, Remove(), GetEnumerator(), LazyDictionary(), Add()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, Perpetuum.Bootstrapper.Modules, Load(), ZoneRequestHandlersModule

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), for(), Perpetuum.Zones.Terrains, OnUpdating()

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Build(), Perpetuum.Builders, ProxyBuilder()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, Perpetuum.Accounting.Characters, ToDictionary(), CharacterProfile

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, ICharacterProfileRepository, GetAllByAccount()

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, IFittingPresetRepository, DeleteById()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, HandleRequest(), ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, CreateRobotFittingPresetFromRecord(), DeleteById(), Get(), GetAll()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, CalculateValue(), Perpetuum.Units.UnitProperties, DetectionStrengthProperty()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, ConvertTilesToList(), LoadEnvironmentSql(), EntityEnvironmentDescription(), Perpetuum.Zones.Environments

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, IsEnoughCapacity(), if(), GetCapacityInfo(), ToDictionary()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, EpForActivityLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Load(), IntrusionsModule, Perpetuum.Bootstrapper.Modules

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, HandleRequest(), MarketGetAveragePrices, Perpetuum.RequestHandlers.Markets

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TeleportQueryWorldChannels

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetMutedCharacters

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Paint(), Activate(), Perpetuum.Items

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Perpetuum.Services.RiftSystem, IRiftManager, Update()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, PBSEgg(), DoSummon(), if(), SetStartCore()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, Get(), CreateSparkFromRecord(), Perpetuum.Services.Sparks, foreach()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, SparkExtension, Perpetuum.Services.Sparks, ToDictionary()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketTradeListView(), OnAddItemClick()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector, SelectRandomFlockByPresence()

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.40
Nodes (5): Creature.cs, if(), SelectOptimalLockIndustrialTargetFor(), OnUnitTileChanged(), UpdateVisibility()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Log(), Perpetuum.Log, ILogger

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), IsPresenceInSpawningState(), Update()

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, SendVolunteerStatusToMembers(), VolunteerCEOService(), if(), GetExpiredVolunteers()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), catch(), TimeoutException(), ArgumentOutOfRangeException()

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, if(), IsMember(), Perpetuum.Groups.Gangs

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, HandleRequest(), ZoneEnvironmentDescriptionList, Perpetuum.RequestHandlers.Zone

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, TransportAssignmentRunning, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule, Load()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Update(), foreach(), Start(), Perpetuum.Zones.Movements

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, EnqueueAccount(), Perpetuum.Services.Relay

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, Perpetuum.Zones.Effects, NoxEffect, GetTargets()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, Perpetuum.Services.HighScores, ToDictionary(), HighScore()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, Perpetuum.Zones.Effects, OnRemoved(), SelfDestructCountdownEffect

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), NewItemRepository(), using(), if()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator, GenerateArtifacts()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot(), foreach()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, ChannelRemoveBan(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, HandleRequest(), ExtensionGetAll(), Perpetuum.RequestHandlers.Extensions

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, GetAllByPresence(), IFlockConfigurationRepository

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): Chat.cs, HandleRequest(), Perpetuum.RequestHandlers, if(), catch()

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, HandleRequest(), Perpetuum.RequestHandlers.Mails

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, LoggerCache(), ILoggerCache, Perpetuum

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, HandleRequest(), GetResearchLevels(), Perpetuum.RequestHandlers.Production

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, NotOfTypeHolder(), if(), foreach(), GetEnumerator()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, GetUnitInfo(), CombatLogHelper(), Perpetuum.Zones.CombatLogs

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, if(), Perpetuum.Modules, Init(), GetModifiers()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ExecuteAsync(), ChangeApplier()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, Perpetuum.RequestHandlers.Channels, ChannelJoin(), HandleRequest()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, GenerateHeat(), OnGathererMaterial(), foreach(), using()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, GeoScannerAmmo(), AddProperty(), CalculateValue()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId(), if()

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, ToDictionary(), Perpetuum.Zones.Environments, EntityEnvironmentDescription

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, LookUpContainerForMissionDeliverItems(), foreach(), if(), DeliverMissionByTargetList()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfo

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarLogList

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterSet, HandleRequest()

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, AnonymousObservable(), Perpetuum.Reactive, _onSubscribe()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, if(), for(), foreach(), DrawRamp()

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetPlantSpeed

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, ContainsOrEquals(), CategoryFlagsNode, Perpetuum.AdminTool.Entities, ParentOf()

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, DoNextRound(), NextRoundProduction()

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), Perpetuum.Network, using()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningAmmoModifier(), MiningCycleTimeModifierProperty(), MiningAmmo(), if()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Generate(), IMineralNodeGenerator, Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator, GetNextID()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, _dispose(), Perpetuum.Threading, AnonymousDisposable()

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, BuildPacket(), VisitLock(), Perpetuum.Zones.Locking, VisitUnitLock()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Perpetuum.Zones.Locking.Locks, Build()

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, Perpetuum.AdminTool.Templates, EntityAttributeFlags(), RobotTemplateEditorEntity

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, Perpetuum.RequestHandlers.Extensions, ExtensionGetAvailablePoints(), HandleRequest()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, YellowPagesDelete(), Perpetuum.RequestHandlers.Corporations.YellowPages, HandleRequest()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, GetCurrentDayTime(), Perpetuum.Services.Daytime

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.40
Nodes (5): MappingException.cs, ArgumentNullException(), GetObjectData(), if(), Open.Nat.Exceptions

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), SparkTeleport, Perpetuum.Services.Sparks.Teleports

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), Perpetuum.Items.Templates, if(), OnBuild()

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, Create(), OnBuild(), OnValidate(), Perpetuum.Items.Templates

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, OnValidate(), ItemTemplate(), if(), OnBuild()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, foreach(), Perpetuum.RequestHandlers, HandleRequest(), if()

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, foreach(), GetDecalibration(), ProductionDataAccess(), if()

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, DistortionMultiplier(), ProductionDecalibration(), Perpetuum.Services.ProductionEngine

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Execute(), DeleteMineralNode(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, ToDictionary(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogEvent()

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, GetDeployerItemDefinition(), ItemDeployerHelper()

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Perpetuum.EntityFramework, if(), OnPropertyChanging(), Clear()

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, Remove(), Perpetuum, return(), ToInsertString()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, CharacterSettingsSet, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterGetZoneInfo

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, GetAll(), IInterzonePresenceConfigurationReader

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, AddChassisBonusAsync(), AddRobotTemplateMergeAsync(), foreach(), if()

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), ICombatLogSaver

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ToDictionary(), Perpetuum.Services.Trading, GetTradeInfo(), ItemTradeInfoBuilder

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, GetCallStack(), if(), Perpetuum

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Diagonal(), Position(), Contains(), ToArea()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Perpetuum, Check(), IArgument

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultList

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Points(), Perpetuum.Services.TechTree, ToDictionary()

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, Perpetuum.Services.TechTree, ToDictionary(), TechTreeGroupInfo

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, WriteLog(), ReturnToHomePosition(), AttackCombatDroneAI(), if()

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionServerInfo()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), Perpetuum.RequestHandlers, SignIn()

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, Perpetuum.RequestHandlers.Production, ProductionPrototypeQuery(), HandleRequest()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, ZoneGetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, Perpetuum.RequestHandlers.Zone, ZoneSetPlantsMode, HandleRequest()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), MarketGlobalAveragePrices(), Perpetuum.RequestHandlers.Markets

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZonePBSTest

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, AccountTransactionLogEvent(), ToDictionary(), Perpetuum.Accounting

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, AccountCreditHandler(), if(), ProcessCreditPayments(), ProcessCreditQueue()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, Perpetuum.Services.Sessions, Contains(), ISessionManager, Get()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, DeselectCharacter(), HasFreeSlot()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, Perpetuum, catch(), GetDictionary(), ICustomDictionary

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), foreach(), Perpetuum.Data

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, AnonymousEnlistmentNotification(), Create(), _onCompleted(), _onRollback()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Convert(), IConverter, Perpetuum.Converters

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, GetAllRewards(), ITrainingRewardRepository, Perpetuum.Zones.Training.Reward

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, Perpetuum.Zones.PBS, OnAction(), ConsumeAmmo(), if()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, GetNext(), Perpetuum.Selectors, ISelector

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, GetEffects(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, TriggerMissionStructure

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, AccountTransactionLogger, BuildCommand(), Perpetuum.Accounting

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionForceEnd()

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, ZoneCreateIsland, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, ProductionFacilityInfo(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, Perpetuum.RequestHandlers.Missions, MissionData(), HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, IfNotExistsInsert(), DeclareIdVar(), Perpetuum.AdminTool.Export

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, ContainerHelper(), GetFromStructure(), if(), GetWithItems()

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, Perpetuum.Services.ProductionEngine, ToDictionary(), ProductionItemInfo()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, LockingTimeProperty(), CalculateValue()

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, Log(), NullLogger

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, HandleRequest(), GetHighScores(), Perpetuum.RequestHandlers

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, IRandomFlockReader, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, ProductionInsuranceQuery(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionSetInsurance

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, if(), return(), Perpetuum

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), GetCalibrationDefault(), foreach(), GetResearchLevel()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, Perpetuum.Data, IDataRecordStepper, DataRecordStepper()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, catch(), if(), Perpetuum.Data, OnCommited()

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendWelcomeMail(), if(), SendMail(), MailEventReport()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, MineralDistance(), for(), MineralExtractor(), if()

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, Perpetuum.Zones.Terrains.Materials.Minerals, LiquidLayer(), AcceptVisitor()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, Enter(), Update(), ToHomeAI()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, Perpetuum.Zones.Effects.ZoneEffects, IZoneEffectRepository, GetZoneEffects()

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, SendHighScoreToPlayer(), if(), CreateHighScoreFromRecord(), HighScore()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterForceDisconnect()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketCreateGammaPlasmaOrders()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Perpetuum.Log.Formatters, Format(), DefaultLogEventFormatter, switch()

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, for(), OnProcessOutputPacketData(), OnProcessReceivedRawData(), Perpetuum.Network

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, CorporationDocumentMonitor, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, HandleRequest(), CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationListMyApplications

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, InitializeComponent(), AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, switch(), OnRepair(), if(), OnAction()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), Perpetuum.Services.ProductionEngine, IProductionDataAccess

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, Perpetuum.Zones.Finders, IPositionFinder

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, PersistentArtifactGenerator(), ArtifactSpawnRate(), if()

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, AppendTo(), VisitTerrainLock(), LockPacketBuilder()

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, OnPropertyChanged(), if(), QueueSave()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), if(), for()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, Perpetuum.AdminTool.Economy, EconomyVelocityRow

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), CheckDeploymentAndThrow(), MobileWorldTeleport()

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, Perpetuum, GlobalConfiguration

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, AppendProperty(), Perpetuum.Common

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), Perpetuum.Zones.Artifacts.Scanners, CreateArtifactScanner()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, CellCoord(), Equals(), if()

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, Perpetuum.Accounting.Characters, CharacterWalletFactory()

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, ZoneCheckRoaming, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderRow

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketPricingTraceRow

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, Perpetuum.Zones.Terrains.Materials, IMaterialLayer

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, for(), if(), SetGroundTypeWithCircle()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), RobotTemplate(), if()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), ToGatheringIndustrialDroneAI(), if()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, Perpetuum.AdminTool.Economy, EconomySinkRow

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, AutoMarketConfigView(), Perpetuum.AdminTool.Views

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, DirectMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Find(), Perpetuum.Zones.Finders.PositionFinders

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, TryGetOptionalPropertiesForLooting(), WriteToStream()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, Perpetuum.Groups.Corporations, ToDictionary(), CorporationDescription

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), CorporationData(), if()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CreateDeployableItem(), CanDeploy(), Perpetuum.Zones.LandMines

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, Perpetuum.Units, ExpiringLosHolder()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): GZip.cs, fixed(), Perpetuum, Decompress()

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), catch(), OnIsLoadingChanged()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), FindHostiles(), if()

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), if(), ReloadAsync()

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, Perpetuum.AdminTool.Economy, LabelMeta()

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, Perpetuum.Zones.Finders, FindOrThrow()

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, ItemPropertyModifier(), if(), InterlockedAddWithOverflowCheck()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, foreach(), catch(), if()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, OnEffectRemoved(), GetTargetsByPosition(), if()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, Perpetuum.AdminTool.Economy, EconomyCorporationWealthRow

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, ProcessDecorator(), TimedProcess(), Update()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, Perpetuum.AdminTool.Economy, EconomySinkData

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateTeleportColumn

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, Perpetuum.RequestHandlers, HandleRequest(), PerpetuumException()

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, PackageUsageRow(), PackageRepository(), while()

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, if(), while(), for()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SendAmmoUpdatePacketToPlayer(), if(), SetAmmo()

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, if(), for(), foreach()

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, IPresenceConfiguration, Perpetuum.Zones.NpcSystem.Presences

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, if(), OnError(), WebberModule()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, AcceptVisitor(), OnAction(), Perpetuum.Modules

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, Perpetuum.Groups.Corporations, IVolunteerCEORepository

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, MissionFilter(), foreach(), if()

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), if(), Perpetuum.Modules.EffectModules

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), if(), UpdateStatus()

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, EconomyPriceIndexRow, Perpetuum.AdminTool.Economy

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), if(), RebuildAmmoPicks()

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, EntityAggregateServices, Perpetuum.Bootstrapper

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), RawSqlChange(), BuildInsert()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged(), OnSelectedEquipmentSetChanged()

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, EconomyNicFlowRow, Perpetuum.AdminTool.Economy

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, RefreshCurrentDayTime(), SendDayTimeNotification(), GameTimeService()

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, if(), for(), MineralScanResultBuilder()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, GameTimeMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, RandomIDGenerator, Fix()

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), CustomDictionary(), foreach()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, if(), TechTreeUnlock(), PerpetuumException()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, WallBuilderModule(), if(), ForceGrowWall()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, using(), PerpetuumException(), CreateMessageToClient()

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, if(), TargetMostHated(), TrySetPrimaryLock()

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, PassableMapBuilder(), foreach(), if()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, GetOrAdd(), if(), OnUpdated()

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, Perpetuum.AdminTool.Economy, EconomyMarketData

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, SparkTeleportDevice, Perpetuum.Items

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, ModuleTemplate(), Create(), if()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, IRobotTemplateRelations, Perpetuum.Items.Templates

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, IRobotTemplateServices, Perpetuum.Items.Templates

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, ILogEvent, Perpetuum.Log

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Info(), Log()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), return(), if()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty(), Perpetuum.Units

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, AbortMissionByRequest()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, SaveLog(), SaveToDb()

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, OnUnitVisibilityUpdated(), UpdateUnitVisibility(), if()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), BaseReown(), if()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, Perpetuum.Items, Dispose(), AddError()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), RoamingState(), foreach()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, GetRobotInfo(), if(), PerpetuumException()

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), foreach(), Perpetuum.RequestHandlers.Markets

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, VisitUnitLock(), VisitTerrainLock(), Perpetuum.Zones.Locking

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): Lock.cs, OnChanged(), if(), Equals()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, EquipmentSetMemberRow, Perpetuum.AdminTool.EquipmentSets

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, Perpetuum.AdminTool.AutoMarket, LabelMeta()

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, if(), ToString(), WeatherInfo()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddNpcLootRowViewModel()

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, Perpetuum, if()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, Perpetuum.Zones.NpcSystem.Flocks, GetSpawnPosition(), GetHomePosition()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, ToString(), OnPropertyChanged(), DynamicProperty()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, LootGeneratorItemInfo(), Perpetuum.Services.Looting

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, if(), ArgumentOutOfRangeException(), CorporationHandler()

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, MissionContainer(), Perpetuum.Services.Looting

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, if(), catch(), OnPropertyChanged()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), if(), Multiply()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), Chat(), _chatLoggerFactory()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, if(), SensorJammerEventArgs(), SensorJammerModule()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, ConstructionModule(), CreateBeam(), DoConstruct()

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, EconomyViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, Perpetuum.RequestHandlers.Intrusion, using(), HandleRequest()

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, action(), OnCompleted(), EnlistVolatile()

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, foreach(), while(), if()

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, LogTransaction(), ItemDeployer(), Deploy()

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, Equals(), if(), DateTimeRange()

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): Transactional.cs, InDoubt(), if(), Enlist()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, NewItemLookups, Perpetuum.AdminTool.NewItem

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, Perpetuum.Zones, PveZone()

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), if(), OnStateChange()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, if(), RefreshDerivedAsync(), foreach()

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, PvpZone(), Perpetuum.Zones

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, IWallet, Perpetuum.Wallets

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): Wallet.cs, OnBalanceUpdating(), SetBalance(), if()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), if(), EscortIndustrialDroneAI()

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), if(), SparkRepository()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, if(), CheckForBrokenLinks(), RandomMission()

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, using()

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, TechTreeNode(), if(), Equals()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, if(), ApplyEffectModifiers(), ModuleProperty()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, Generate(), MissionStructureNameGenerator

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), Perpetuum.Zones.Effects.ZoneEffects, GetHashCode()

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, Perpetuum.AdminTool.Seasons, TodaysDailyObjectiveRow()

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, CalculateValue(), if(), Perpetuum.Modules.ModuleProperties

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, CollectProductionComponents(), ProductionComponentCollector(), Visit()

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, AddEffectModifier(), if(), HarvestingAmountModifierProperty()

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, IBlobEmitter, Perpetuum.Zones.Blobs.BlobEmitters

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, ArtifactLootItems(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), GetHashCode(), Perpetuum.Comparers

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, Perpetuum.Bootstrapper, RobotTemplateServices

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), OnFlushing(), if()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, Perpetuum.RequestHandlers.Markets, using(), HandleRequest()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, ISparkRepository, Perpetuum.Services.Sparks

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, if(), WriteLog(), HomingAI()

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), if(), ProductionDescription()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, WriteLog(), if(), EscortCombatDroneAI()

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, HarvestingIndustrialTurretAI()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, if(), DynamicCalibrationProgram(), ToDictionary()

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, SensorBoosterModule(), OnApplyingEffect(), AddProperty()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), ConvertFromString(), if()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, GetItemSummary, HandleRequest(), Perpetuum.RequestHandlers

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, if(), RepathToTarget(), HunterApproachAI()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.50
Nodes (4): SessionID.cs, Equals(), SessionID(), New()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByAccount(), GetByCharacter(), IsOnline()

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, GetGangMembers(), SendPacketToGang(), if()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, if(), SetupEffect(), ApplyEffectToTargets()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, if(), ExtensionResetCharacter(), PerpetuumException()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), CharacterSocial(), LoadFromDb()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, GetMostHatedHostile(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetOnline

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, ContainerFinder(), if(), Visit()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), TryGetPropertyModifier(), Perpetuum.Items

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, CreateItem(), return(), ItemHelper()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, Perpetuum.Items.Templates, IRobotTemplateRelation

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), if(), AddProperty()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): Hostile.cs, Hostile(), OnThreatUpdated(), if()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, if(), ItemInfo(), Equals()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, Visit(), AddItemTradeInfo(), TradeItem()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, FlockRepository(), LoadPresencePicksAsync(), while()

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, Perpetuum.AdminTool.NewRobot, OnNameChanged()

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, Update(), while(), Perpetuum.Players

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, foreach(), PackageItemPickItem(), if()

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, TranslationStore(), if(), foreach()

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using()

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), ApplyEffectModifiers()

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, ReprocessSessionMember(), foreach(), if()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnPickAttributeClick(), if(), OnRemoveStatClick()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, NeutralBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), Perpetuum.Accounting, GetProductInfos()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, MtProduct, Perpetuum.Accounting

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), if(), Equals()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, SpawnAll(), StrongholdRiftManager(), SpawnRift()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, IAccountWallet, Perpetuum.Accounting

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, CreateAccountFromRecord(), if(), Get()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyMoneySupplyView()

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, CreateStateMessageBuilder(), RelayStateService(), SendStateToAll()

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, UnitScanner(), AddScannedItem(), Visit()

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, IsPassed(), action(), ShiftedConsumerTimer()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Start(), Perpetuum.Zones.Movements, Update()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, Perpetuum.AdminTool.Views, EconomyView()

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow, Perpetuum.AdminTool.AutoMarket

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, GetAffectedTargetsRecursively(), if(), ScorcherModule()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, AggressiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, OreNpcSpawnMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapStateMessage()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, if(), PerpetuumException(), CharacterSelect()

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, Create(), OnValidate(), RobotInventoryTemplate()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, GetStandingServerEntityToPlayerHierarchy(), SendStandingToDefaultCorps(), if()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneFixPBS

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, IsInLineOfSight(), OnDebugLOS(), if()

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, PresenceFactory(), Perpetuum.Zones.NpcSystem.Presences

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, if(), RobotComponentTemplate(), foreach()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, foreach(), Perpetuum.AdminTool.Editing, Build()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, EntitiesSnapshot, Perpetuum.AdminTool.Entities

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, SeasonRepository(), SendMessageToAll(), if()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, Perpetuum.AdminTool.Entities, StatRow()

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, AggregateFieldPickItem, Perpetuum.AdminTool.EquipmentSets

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, if(), PBSReactor(), AddReactorInfo()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, Perpetuum.Services.Channels, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, while(), ChassisBonusRow(), NewRobotRepository()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, WriteLog(), if(), RetreatCombatDroneAI()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, if(), SaveLayer(), IntervalLayerSaver()

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), CheckDeploymentAndThrow(), MobileStrongholdTeleport()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, TrainingReward(), Perpetuum.Zones.Training.Reward

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, ExtensionPickItem(), Perpetuum.AdminTool.NewItem

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), RebuildAvailableFields(), if()

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, Perpetuum.Units, UnitUpdatedEventArgs

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, RiftsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, DiscordIntegrationMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, Perpetuum.Services.EventServices.EventMessages, WeatherEventMessage()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityServices, IEntityFactory, Perpetuum.EntityFramework

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, EquipmentSetBonusResult(), Perpetuum.Robots.EquipmentSets

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, Perpetuum.AdminTool.AutoMarket, AddAutoMarketItemPickItem

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, ZoneEnterInfo(), Perpetuum.Zones

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, Open.Nat.EventArgs, DeviceEventArgs()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, Open.Nat.Upnp, DiscoveryResponseMessage()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, Update(), SupportModuleActivator()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), Perpetuum.AdminTool.Templates, while()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, OnPropertyChanged(), if(), RefreshAvailableMaterials()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, AddFlockRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, Perpetuum.AdminTool.ViewModels, AddLanguageViewModel()

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedEquipmentSetChanged(), Perpetuum.AdminTool.Seasons, OnSelectedPackageChanged()

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, if(), ExtensionRemoveLevel(), foreach()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, Perpetuum.Zones.RemoteControl, RemoteChannelEventHandler(), Equals()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, PerpetuumException(), if(), RobotTemplateUpdate()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, HandleRequest(), CorporationSetInfo, Perpetuum.RequestHandlers.Corporations

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, PBSCheckDeployment, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesSearch, HandleRequest()

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, CoreRecharger, NullCoreRecharger, Perpetuum.Units

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, ActiveAI(), if(), foreach()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, Perpetuum.AdminTool.Views, EconomySinkEffectivenessView()

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateUniversalCoin(), Coin(), CreateICSCoin()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, if(), foreach(), CorePumpHandler()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, Perpetuum.Zones.Teleporting, CreateDeployableItem(), if()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, Perpetuum.Robots, foreach(), Build()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, Perpetuum.Services.ExtensionService, foreach(), if()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, RobotLeg(), Perpetuum.Robots

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendNewPlayerTutorialMessage(), SendWelcomeMessageExitTutorial(), Perpetuum.Services.Channels

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, Perpetuum.Services.MissionEngine, RandomMissionItem

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, AddProperty(), if(), SensorDampenerModule()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum.cs, Perpetuum

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): DamageType.cs, DamageType.cs, Perpetuum.Modules.Weapons

### Community 2652 - "Entity (Community 2652)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting, TeleportDescriptionType.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelMemberRole.cs, ChannelMemberRole.cs

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs, Perpetuum.AdminTool.Economy

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, foreach(), if()

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): MaterialType.cs, MaterialType.cs, Perpetuum.Zones.Terrains.Materials

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, SeasonActivityType.cs, Perpetuum.Services.Seasons

### Community 2653 - "Entity (Community 2653)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, ServerMessageRecipient.cs, Perpetuum.Services.Relay

### Community 2640 - "Entity (Community 2640)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, Perpetuum.PathFinders, PathFinderNodeType.cs

### Community 2643 - "Entity (Community 2643)"
Cohesion: 1.00
Nodes (3): Perpetuum.Robots, RobotComponentType.cs, RobotComponentType.cs

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2636 - "Entity (Community 2636)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, ArmorProperty(), if()

### Community 2657 - "Entity (Community 2657)"
Cohesion: 1.00
Nodes (3): UnitDataType.cs, UnitDataType.cs, Perpetuum.Units

### Community 2647 - "Entity (Community 2647)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, Perpetuum.Services.Channels, ChannelNotify.cs

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, ServerMessageType.cs, Perpetuum.Services.Relay

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, SendMessage(), using()

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): InsuranceType.cs, Perpetuum.Services.Insurance, InsuranceType.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2474 - "Entity (Community 2474)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2477 - "Entity (Community 2477)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, MarketPriceCollector(), if()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, Perpetuum, AccessLevel.cs

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Reinforcements, ReinforcementType.cs, ReinforcementType.cs

### Community 2482 - "Entity (Community 2482)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, if(), foreach()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, SetStanding(), if()

### Community 2485 - "Entity (Community 2485)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, StaticSpawnState(), if()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2475 - "Entity (Community 2475)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, PortalSpawner(), if()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, DefinitionConfigRow.cs, DefinitionConfigRow.cs

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, Perpetuum.ExportedTypes, AttributeFlags.cs

### Community 2421 - "Entity (Community 2421)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem, PropertyModifierRow.cs

### Community 2424 - "Entity (Community 2424)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, if(), foreach()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, ResearchCostRow.cs, ResearchCostRow.cs

### Community 2420 - "Entity (Community 2420)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewStatRow.cs, NewStatRow.cs

### Community 2422 - "Entity (Community 2422)"
Cohesion: 1.00
Nodes (3): Perpetuum.EntityFramework, EntityDbState.cs, EntityDbState.cs

### Community 2426 - "Entity (Community 2426)"
Cohesion: 1.00
Nodes (3): PmpConstants.cs, Open.Nat.Pmp, PmpConstants.cs

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): Relic.cs, Perpetuum.Services.Relics.Relics, Relic.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 1.00
Nodes (3): BehaviorType.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, foreach(), if()

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, WaypointMovement(), if()

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, PerpetuumException(), if()

### Community 2505 - "Entity (Community 2505)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, if(), ZoneSetBaseDetails()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, foreach(), if()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2511 - "Entity (Community 2511)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Faction.cs, Faction.cs, Perpetuum.Zones.NpcSystem

### Community 2506 - "Entity (Community 2506)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, PreMadeMailNames.cs, PreMadeMailNames.cs

### Community 2446 - "Entity (Community 2446)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, ApplyMode.cs, Perpetuum.AdminTool.Settings

### Community 2450 - "Entity (Community 2450)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, if(), ItemErrorNotifier()

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): Perpetuum.GenXY, GenxyToken.cs, GenxyToken.cs

### Community 2444 - "Entity (Community 2444)"
Cohesion: 1.00
Nodes (3): Perpetuum.Common.Loggers.Transaction, TransactionType.cs, TransactionType.cs

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, GridDistricts.cs, Perpetuum.Collections.Spatial

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, if(), foreach()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2447 - "Entity (Community 2447)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2456 - "Entity (Community 2456)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2453 - "Entity (Community 2453)"
Cohesion: 1.00
Nodes (3): AllianceRole.cs, AllianceRole.cs, Perpetuum.Groups.Alliances

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): PinSlot.cs, Perpetuum.Services.EventServices.EventMessages, PinSlot.cs

### Community 2457 - "Entity (Community 2457)"
Cohesion: 1.00
Nodes (3): NpcState.cs, Perpetuum.Services.EventServices.EventMessages, NpcState.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2469 - "Entity (Community 2469)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2467 - "Entity (Community 2467)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, DoChange(), Perpetuum.RequestHandlers.Zone.Containers

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, CharacterConstants.cs, Perpetuum.Accounting.Characters

### Community 2468 - "Entity (Community 2468)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2462 - "Entity (Community 2462)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, CoreAcceptHandler.cs, Perpetuum.Zones.PBS

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects, ReadWriteRole.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections, PBSConnectionType.cs

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2470 - "Entity (Community 2470)"
Cohesion: 1.00
Nodes (3): Perpetuum, EpForActivityType.cs, EpForActivityType.cs

### Community 2466 - "Entity (Community 2466)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, if(), return()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, NonPersistentArtifactGenerator(), if()

### Community 2547 - "Entity (Community 2547)"
Cohesion: 1.00
Nodes (3): IndustrialValueType.cs, Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, foreach(), if()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailFolder.cs, MailFolder.cs

### Community 2540 - "Entity (Community 2540)"
Cohesion: 1.00
Nodes (3): PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants, PlantType.cs

### Community 2548 - "Entity (Community 2548)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2549 - "Entity (Community 2549)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, NpcTemplateType.cs, Perpetuum.Zones.NpcSystem

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, if(), TrySetPrimaryLock()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): PresenceType.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2541 - "Entity (Community 2541)"
Cohesion: 1.00
Nodes (3): ITerraformHandler.cs, Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs

### Community 2542 - "Entity (Community 2542)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, foreach(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains, LayerType.cs, LayerType.cs

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategy.cs

### Community 2539 - "Entity (Community 2539)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals

### Community 2443 - "Entity (Community 2443)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers

### Community 2432 - "Entity (Community 2432)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2436 - "Entity (Community 2436)"
Cohesion: 1.00
Nodes (3): Perpetuum.Containers, ContainerAccess.cs, ContainerAccess.cs

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2435 - "Entity (Community 2435)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, if(), OnPropertyChanged()

### Community 2437 - "Entity (Community 2437)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, if(), EnergyVampireModule()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, if(), FalloffProperty()

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, CorporationRemoveMember(), if()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): UpdatePacketControl.cs, Perpetuum.Units, UpdatePacketControl.cs

### Community 2528 - "Entity (Community 2528)"
Cohesion: 1.00
Nodes (3): MailType.cs, MailType.cs, Perpetuum.Services.Mail

### Community 2525 - "Entity (Community 2525)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): UnitUpdateTypes.cs, UnitUpdateTypes.cs, Perpetuum.Units

### Community 2529 - "Entity (Community 2529)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2530 - "Entity (Community 2530)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, ZoneArtifactReader(), if()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, CopyToPointer(), Perpetuum

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): CombatEventHandler.cs, CombatEventHandler.cs, Perpetuum.Zones.CombatLogs

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2522 - "Entity (Community 2522)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, CharacterSocialExtensions.cs, CharacterSocialExtensions.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, if(), HunterRetreatAI()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, PackItem(), Visit()

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, EffectCategory.cs, Perpetuum.ExportedTypes

### Community 2689 - "Entity (Community 2689)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, HostOnlineStateWriter(), UpdateHostStateToDb()

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2693 - "Entity (Community 2693)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): HostState.cs, HostState.cs, Perpetuum.Host

### Community 2695 - "Entity (Community 2695)"
Cohesion: 1.00
Nodes (3): LogType.cs, LogType.cs, Perpetuum.Log

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): RequestHandlerFactory.cs, RequestHandlerFactory.cs, Perpetuum.Host.Requests

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Gangs, GangRole.cs, GangRole.cs

### Community 2687 - "Entity (Community 2687)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 1.00
Nodes (3): CorporationLogType.cs, Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs

### Community 2684 - "Entity (Community 2684)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, return(), if()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, Perpetuum.Groups.Corporations, CorporationRole.cs

### Community 2620 - "Entity (Community 2620)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Keywords.cs, Perpetuum

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): Open.Nat, PortMapper.cs, PortMapper.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): ConverterExtensions.cs, Perpetuum.Converters, ConverterExtensions.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2626 - "Entity (Community 2626)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, if(), RemoteControlledCreature()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): CorporationDocumentType.cs, CorporationDocumentType.cs, Perpetuum.Groups.Corporations

### Community 2632 - "Entity (Community 2632)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2628 - "Entity (Community 2628)"
Cohesion: 1.00
Nodes (3): GroundType.cs, Perpetuum.Zones.Terrains, GroundType.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials.Plants, PlantScannerMode.cs, PlantScannerMode.cs

### Community 2624 - "Entity (Community 2624)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2617 - "Entity (Community 2617)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, SlotFlags.cs, Perpetuum.Modules

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AssaultRemoteControllerModule(), AddProperty()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, Perpetuum.Zones.Terrains, BlockingFlags.cs

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, SparkRemove(), if()

### Community 2682 - "Entity (Community 2682)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2666 - "Entity (Community 2666)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, OnPropertyChanged(), if()

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): IntrusionEvents.cs, IntrusionEvents.cs, Perpetuum.Zones.Intrusion

### Community 2661 - "Entity (Community 2661)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Locking, LockState.cs, LockState.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2667 - "Entity (Community 2667)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2670 - "Entity (Community 2670)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, if(), OnRemoveClick()

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories

### Community 2669 - "Entity (Community 2669)"
Cohesion: 1.00
Nodes (3): AddKeyViewModel.cs, AddKeyViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2681 - "Entity (Community 2681)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, Get(), if()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, NormalizeDirection(), if()

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2663 - "Entity (Community 2663)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2676 - "Entity (Community 2676)"
Cohesion: 1.00
Nodes (3): Finalizer.cs, Finalizer.cs, Open.Nat

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2673 - "Entity (Community 2673)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, if(), using()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationBulletinEvent.cs, CorporationBulletinEvent.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, if(), using()

### Community 2659 - "Entity (Community 2659)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, Perpetuum.Units, UnitStateFlags.cs

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Seasons, SeasonScoringMode.cs, SeasonScoringMode.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, SparkChange(), if()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2574 - "Entity (Community 2574)"
Cohesion: 1.00
Nodes (3): PresetChannelRoles.cs, PresetChannelRoles.cs, Perpetuum.Services.Channels

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, if(), LockValidator()

### Community 2589 - "Entity (Community 2589)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, Perpetuum.Services.RiftSystem.StrongholdRifts, GetAllInZone()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2588 - "Entity (Community 2588)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationProgramBase.cs, CalibrationProgramBase.cs

### Community 2580 - "Entity (Community 2580)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, MarketItemsInRange(), if()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels, NewEntityViewModel.cs

### Community 2579 - "Entity (Community 2579)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, Perpetuum.ExportedTypes, DefinitionNames.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, if(), RebuildColumns()

### Community 2586 - "Entity (Community 2586)"
Cohesion: 1.00
Nodes (3): EventType.cs, EventType.cs, Perpetuum.Services.EventServices

### Community 2575 - "Entity (Community 2575)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2600 - "Entity (Community 2600)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2610 - "Entity (Community 2610)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, CorporationSetMemberRole(), if()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, if(), foreach()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2609 - "Entity (Community 2609)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, AggregateField.cs, Perpetuum.ExportedTypes

### Community 2605 - "Entity (Community 2605)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Perpetuum, Stubs.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2598 - "Entity (Community 2598)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, ZonePositionFinder(), Perpetuum.Zones.Finders

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, CombatLogType.cs, Perpetuum.Units

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, Perpetuum.Zones.PBS, PBSEventType.cs

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs, EquipmentSetThresholdRow.cs

### Community 2601 - "Entity (Community 2601)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, PBSEnergyState.cs, Perpetuum.Zones.PBS

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, MarketAvailableItems(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2560 - "Entity (Community 2560)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, SupportDrone(), IsHostile()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2568 - "Entity (Community 2568)"
Cohesion: 1.00
Nodes (3): AccountState.cs, Perpetuum.Accounting, AccountState.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, AccessRoles.cs, Perpetuum

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2567 - "Entity (Community 2567)"
Cohesion: 1.00
Nodes (3): AccountExtensionPenaltyType.cs, Perpetuum.Accounting, AccountExtensionPenaltyType.cs

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): TurretType.cs, Perpetuum.Zones.RemoteControl, TurretType.cs

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, Perpetuum.Zones, ZoneType.cs

### Community 2572 - "Entity (Community 2572)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, JoinChannel(), SetMemberRole()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 1.00
Nodes (3): Visibility.cs, Perpetuum.Zones, Visibility.cs

### Community 2555 - "Entity (Community 2555)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.PBS, PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, Perpetuum.Zones, ZoneEnterType.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, Perpetuum.AdminTool.NewItem, BasicPanelMode.cs

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, TechTreePlacementRow.cs, TechTreePlacementRow.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, Open.Nat.Utils, WellKnownConstants.cs

### Community 2491 - "Entity (Community 2491)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, OnPropertyChanged(), if()

### Community 2494 - "Entity (Community 2494)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, NameOf(), Perpetuum.AdminTool.Translations

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, MarketRemoveItems(), if()

### Community 2499 - "Entity (Community 2499)"
Cohesion: 1.00
Nodes (3): TierType.cs, Perpetuum.ExportedTypes, TierType.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, TechTreePointType.cs, Perpetuum.ExportedTypes

### Community 2495 - "Entity (Community 2495)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, if(), OnRemoveClick()

### Community 2497 - "Entity (Community 2497)"
Cohesion: 1.00
Nodes (3): ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs, Perpetuum.Bootstrapper

### Community 2502 - "Entity (Community 2502)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, MarketCreateSellOrder(), if()

### Community 2501 - "Entity (Community 2501)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, SetIntrusionSiteMessage(), if()

### Community 2496 - "Entity (Community 2496)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, if(), CorporationDonate()

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewItem, NewComponentRow.cs, NewComponentRow.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2700 - "Entity (Community 2700)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (2): Perpetuum.Services.TechTree, LogType.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

### Community 2710 - "Entity (Community 2710)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

