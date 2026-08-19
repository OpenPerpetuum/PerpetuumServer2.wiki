# Graph Report - src  (2026-08-19)

## Summary
- 20827 nodes · 35165 edges · 2747 communities detected
- Extraction: 100% EXTRACTED · 0% INFERRED · 0% AMBIGUOUS

## God Nodes (most connected - your core abstractions)
1. `RelocateItems` - 3 edges
2. `TrashItems` - 3 edges
3. `IWeatherService` - 3 edges
4. `ILootItemRepository` - 3 edges
5. `ChangeAmmo` - 3 edges
6. `LootItemRepository` - 3 edges
7. `ListContainer` - 3 edges
8. `SetItemName` - 3 edges
9. `UnpackItems` - 3 edges
10. `UnstackAmount` - 3 edges

## Surprising Connections (you probably didn't know these)
- None detected - all connections are within the same source files.

## Communities

### Community 0 - "Entity (Community 0)"
Cohesion: 0.03
Nodes (73): AdminCommandHandlers.cs, SetMaxSessions(), Secure(), EPBonusSet(), CountOfPlayers(), GiveItem(), GetWeather(), ZonePlaceWall() (+65 more)

### Community 1 - "Entity (Community 1)"
Cohesion: 0.06
Nodes (72): Unit.cs, Unit.cs, AddToZone(), ActualMassProperty(), AddProperty(), SensorStrengthProperty(), SendRefreshUnitPacket(), using() (+64 more)

### Community 2 - "Entity (Community 2)"
Cohesion: 0.03
Nodes (70): MissionInProgress.cs, WriteTargetOrder(), WriteAllTargetsToSql(), while(), SetIssuerCorporationAndAllianceByConfigMission(), SendZoneNewMission(), FilterUnwantedComponents(), FilterParticipants() (+62 more)

### Community 3 - "Entity (Community 3)"
Cohesion: 0.03
Nodes (65): Character.cs, GetCachedAccountId(), GetCharactersDockedInBase(), GetByNick(), GetAlliance(), GetByEid(), CleanGameRelatedData(), CheckPrivilegedTransactionsAndThrowIfFailed() (+57 more)

### Community 4 - "Entity (Community 4)"
Cohesion: 0.03
Nodes (63): Player.cs, CamouflageBonus(), CalculateTokensDrop(), ApplyTeleportSicknessEffect(), OnLockStateChanged(), OnLockError(), OnEffectChanged(), OnCellChanged() (+55 more)

### Community 5 - "Entity (Community 5)"
Cohesion: 0.07
Nodes (58): RandomTargetObjects.cs, RandomTargetObjects.cs, UseSwitchRandomTarget(), SetTargetPosition_RandomTarget(), SetSecondaryDefinitionFromMissionItemsPool(), ScanMineralRandomTarget(), ScaleQuantityWithMissionLevel(), ResolveGenericLocation() (+50 more)

### Community 6 - "Entity (Community 6)"
Cohesion: 0.07
Nodes (56): Corporation.cs, Corporation.cs, AddMember(), OnMemberRemoved(), OnDeleteFromDb(), WriteRenameHistory(), WriteMemberHistory(), ToDictionary() (+48 more)

### Community 7 - "Entity (Community 7)"
Cohesion: 0.10
Nodes (53): LootContainer.cs, LootContainer.cs, LootContainer.cs, LootContainerProgressInfoPacketBuilder(), LootContainerBuilder(), using(), TakeLoots(), SetType() (+45 more)

### Community 8 - "Entity (Community 8)"
Cohesion: 0.08
Nodes (51): ZoneMissionTargetObjects.cs, ZoneMissionTargetObjects.cs, ScanContainerZoneTarget(), ScanContainerEventInfo(), OnTargetComplete(), LootZoneTarget(), OnHandleMissionEvent(), LootMissionEventInfo() (+43 more)

### Community 9 - "Entity (Community 9)"
Cohesion: 0.08
Nodes (48): GenxyReader.cs, GenxyReader.cs, return(), ReadValueAsString(), ReadValueAsArray(), ReadPositionArray(), ReadPoint(), ReadPosition() (+40 more)

### Community 10 - "Entity (Community 10)"
Cohesion: 0.08
Nodes (47): AccountManager.cs, AccountManager.cs, walletFactory(), UnlockEpAndReset(), GetBoostMultiplier(), GetBoostedExtensionPoints(), GetActiveCharactersCount(), foreach() (+39 more)

### Community 11 - "Entity (Community 11)"
Cohesion: 0.04
Nodes (46): ZoneSession.cs, HandleTakeLoot(), HandleSetTerrainLockParameters(), HandleSetPrimaryLock(), HandleGangDoodle(), HandleEnablePvp(), for(), EnqueueLayerUpdates() (+38 more)

### Community 12 - "Entity (Community 12)"
Cohesion: 0.09
Nodes (45): MissionTargetFactory.cs, MissionTargetFactory.cs, LockUnitMissionTarget(), KillRandomTarget(), ItemSupplyRandomTarget(), HarvestPlantRandomTarget(), FindArtifactMissionTarget(), FetchItemRandomTarget() (+37 more)

### Community 14 - "Entity (Community 14)"
Cohesion: 0.09
Nodes (44): PBSFacilities.cs, PBSFacilities.cs, PerpetuumException(), Perpetuum.Services.ProductionEngine, ReturnReservedItems(), return(), PBSResearchKitForgeFacility(), PBSReprocessorFacility() (+36 more)

### Community 18 - "Entity (Community 18)"
Cohesion: 0.09
Nodes (44): CorporationManager.cs, CorporationManager.cs, CorporationInviteInfo(), CorporateInvites, ContainsInvite(), GetJoinTime(), GetLeaveTime(), GetJoinEnd() (+36 more)

### Community 15 - "Entity (Community 15)"
Cohesion: 0.05
Nodes (44): RandomMissionTarget.cs, RandomMissionTarget(), ProcessSecondaryQuantity(), GetSourceTargetForPrimaryDefinition(), GetSourceTargetForPrimaryAndSolve(), GetCombinedDefinitionFromPools(), GetArtifactFromPool(), foreach() (+36 more)

### Community 17 - "Entity (Community 17)"
Cohesion: 0.05
Nodes (44): PBSHelper.cs, LazyInitBlockingRadiusByEgg(), IsUnitOrEggOwnedByCorp(), IsPlaceableOutsideOfBase(), CheckWallPlantingAndThrow(), CheckSlopeInRadiusWithBeams(), catch(), GetCapsuleDefinitionByPBSObject() (+36 more)

### Community 16 - "Entity (Community 16)"
Cohesion: 0.05
Nodes (44): Outpost.cs, GetEffectBonusStabilityThreshold(), GetDockingRightsStabilityLimit(), GetDockingRightsLog(), ClearSiteMessage(), GetOwnerRefundMultiplier(), GetMessageChangeLog(), GetIntrusionStabilityPublicLog() (+36 more)

### Community 13 - "Entity (Community 13)"
Cohesion: 0.05
Nodes (44): ProductionProcessor.cs, using(), StartCalibrationProgramForge(), Update(), select(), return(), ScaleComponentsAmount(), ProcessProductions() (+36 more)

### Community 19 - "Entity (Community 19)"
Cohesion: 0.05
Nodes (43): MissionTargetInProgress.cs, SendTargetStatusToGangOnCommitted(), return(), SendTargetStatusToGang(), SendTargetStatusToGangAsync(), ToString(), ToDictionary(), SetSuccessInfo() (+35 more)

### Community 20 - "Entity (Community 20)"
Cohesion: 0.09
Nodes (43): PBSReinforceHandler.cs, PBSReinforceHandler.cs, catch(), CalculateReinforceEnd(), AddToDictionary(), ActiveReinforceState(), if(), GetReinforceCounterMax() (+35 more)

### Community 21 - "Entity (Community 21)"
Cohesion: 0.05
Nodes (42): MissionDataCache.cs, CreateSlimMissionInfo(), CreateLocationsDictionary(), CreateLocationInfo(), GetMaximumPeriod(), GetMissionConstantValue(), GetMissionCategoryByType(), GetGeoscanDocumentByMineral() (+34 more)

### Community 22 - "Entity (Community 22)"
Cohesion: 0.05
Nodes (40): MissionTargetVisitor.cs, Visit_MissionTarget_prototype(), Visit_MissionTarget_massproduce(), Visit_MissionTarget_pop_npc(), Visit_MissionTarget_loot_item(), Visit_MissionTarget_summon_npc_egg(), Visit_MissionTarget_spawn_item(), Visit_MissionTarget_submit_item() (+32 more)

### Community 23 - "Entity (Community 23)"
Cohesion: 0.05
Nodes (39): Market.cs, CreateSellOrder(), CreateBuyOrder(), ClearVendorItems(), IsOnTrainingZone(), InsertStatsForPeriod(), IsOnGammaZone(), InsertVendorBuyOrder() (+31 more)

### Community 24 - "Entity (Community 24)"
Cohesion: 0.10
Nodes (38): PBSDockingBase.cs, PBSDockingBase.cs, OnEnterZone(), OnDeleteFromDb(), OnDockingBaseDeployed(), OnDead(), GetNetworkNodeRange(), GenerateTerritoryDictionary() (+30 more)

### Community 25 - "Entity (Community 25)"
Cohesion: 0.11
Nodes (37): ActiveModule.States.cs, ActiveModule.States.cs, AmmoHandlerState(), ActiveState(), ActiveModule, Update(), SwitchTo(), UnloadAmmo() (+29 more)

### Community 26 - "Entity (Community 26)"
Cohesion: 0.05
Nodes (37): Position.cs, GetAngle(), Clamp(), CompareTo(), ToPointF(), ToCellCoord(), ToDoubleString2D(), ToPoint() (+29 more)

### Community 28 - "Entity (Community 28)"
Cohesion: 0.06
Nodes (36): MissionInProgress.cs, CollectComponentsForCPRG(), CleanUpAllTargets(), AddStaticInfoDictionary(), ChooseNpcRace(), SpawnTargets(), SetSuccessToMissionLog(), SnapPopNpcTargetsToPreviousStructures() (+28 more)

### Community 27 - "Entity (Community 27)"
Cohesion: 0.06
Nodes (36): Robot.cs, OnLockStateChanged(), OnUpdate(), Perpetuum.Robots, OnEnterZone(), OnDamageTaken(), OnDeleteFromDb(), OnBeforeRemovedFromZone() (+28 more)

### Community 29 - "Entity (Community 29)"
Cohesion: 0.12
Nodes (34): Session.cs, Session.cs, using(), SignIn(), Start(), SignOut(), OnRsaKeyReceived(), OnProcessOutputRawData() (+26 more)

### Community 31 - "Entity (Community 31)"
Cohesion: 0.12
Nodes (33): PBSConnectionHandler.cs, PBSConnectionHandler.cs, ToDictionary(), return(), SendEventToNetwork(), SetWeight(), RemoveConnectedObject(), RemoveAllConnections() (+25 more)

### Community 30 - "Entity (Community 30)"
Cohesion: 0.12
Nodes (33): FakeDataReader.cs, FakeDataReader.cs, GetInt32(), GetGuid(), GetInt16(), GetFloat(), Perpetuum.Tests.Fakes.Data, IsDBNull() (+25 more)

### Community 32 - "Entity (Community 32)"
Cohesion: 0.12
Nodes (32): SeasonService.cs, SeasonService.cs, NotifyOnlinePlayersSeasonStarted(), if(), for(), foreach(), SendIntroMail(), SendFinalStandingsMail() (+24 more)

### Community 33 - "Entity (Community 33)"
Cohesion: 0.06
Nodes (32): ZoneDrawStatMap.cs, CreateNewFlagsMap(), CreateMineralsToNormalizedBitmap(), CreateMissionTargetsMap(), CreateDecorBlockingMap(), CreateBlockingMap(), CreateControlMap(), CreateControlFlagMap() (+24 more)

### Community 34 - "Entity (Community 34)"
Cohesion: 0.06
Nodes (32): MissionTarget.cs, UpdatePositionById(), ToDictionary(), ToString(), UpdatePosition(), while(), UpdatePositionByStructureEid(), MissionTarget() (+24 more)

### Community 35 - "Entity (Community 35)"
Cohesion: 0.13
Nodes (31): DockingBase.cs, DockingBase.cs, AcceptVisitor(), JoinChannel(), IsOnGammaZone(), IsVisible(), GetPublicContainerWithItems(), GetProductionFacilities() (+23 more)

### Community 40 - "Entity (Community 40)"
Cohesion: 0.06
Nodes (31): ProductionLine.cs, GetMaterialPoints(), GetMaterialAmountMultiplier(), GetMaterialEfficiencyPercentage(), GetTimePoints(), GetTimeMultiplier(), GetOrCreateCalibrationProgram(), GetTimeEfficiencyPercentage() (+23 more)

### Community 39 - "Entity (Community 39)"
Cohesion: 0.06
Nodes (31): Mill.cs, LineStart(), GetSlotExtensionBonus(), GetTimeExtensionBonus(), DecalibrateLine(), catch(), CreateWithRandomEID(), GetMaterialExtensionBonus() (+23 more)

### Community 36 - "Entity (Community 36)"
Cohesion: 0.06
Nodes (31): SeasonRepository.cs, AddActivityRate(), GetSetMemberDefinitions(), GetPackageItems(), GetParticipantRankings(), GetObjectives(), TryMarkIntroMailSent(), season_tier_claims() (+23 more)

### Community 37 - "Entity (Community 37)"
Cohesion: 0.13
Nodes (31): Rift.cs, Rift.cs, if(), IDespawningPortal, IConfigurablePortal, DespawningTargettedPortal(), UseItem(), TryActivate() (+23 more)

### Community 38 - "Entity (Community 38)"
Cohesion: 0.06
Nodes (31): SmartCreature.cs, OnUpdate(), OnUnitLockStateChanged(), OnUnitTileChanged(), ShouldFlee(), switch(), Position(), Perpetuum.Zones.NpcSystem (+23 more)

### Community 42 - "Entity (Community 42)"
Cohesion: 0.07
Nodes (30): Outpost.cs, DegradeIntrusionProductionStack(), CheckIntrusionStartTimeAsync(), CleanUpIntrusionProductionStack(), ProcessStabilityChange(), InsertProductionLog(), OnIntrusionSiteInfoUpdated(), Outpost() (+22 more)

### Community 41 - "Entity (Community 41)"
Cohesion: 0.07
Nodes (30): BinaryStream.cs, PutLong(), Position(), PutInt(), Perpetuum, AppendObject(), AppendBool(), AppendDouble() (+22 more)

### Community 43 - "Entity (Community 43)"
Cohesion: 0.14
Nodes (29): PBSProductionFacilityNode.cs, PBSProductionFacilityNode.cs, RefreshInfo(), PostCoreSubtract(), Perpetuum.Zones.PBS.ProductionNodes, PBSProductionFacilityNode(), ToDictionary(), SendMessageToProductionEngineOnConnection() (+21 more)

### Community 44 - "Entity (Community 44)"
Cohesion: 0.07
Nodes (29): ProductionFacility.cs, EndProduction(), GetFacilityBonus(), GetFacilityInfo(), GetStandingPoints(), GetSlotExtensionBonus(), GetStandingOfOwnerToCharacter(), ToString() (+21 more)

### Community 45 - "Entity (Community 45)"
Cohesion: 0.14
Nodes (28): MissionTargetObjects.cs, MissionTargetObjects.cs, ReachPositionMissionTarget(), PrototypeMissionTarget(), PopNpcMissionTarget(), Perpetuum.Services.MissionEngine.MissionTargets, UseItemsupplyMissionTarget(), UseSwitchMissionTarget() (+20 more)

### Community 46 - "Entity (Community 46)"
Cohesion: 0.14
Nodes (28): LockHandler.cs, LockHandler.cs, foreach(), AddLock(), CancelLock(), IsInLockingRange(), GetPrimaryLock(), GetSecondaryLocks() (+20 more)

### Community 47 - "Entity (Community 47)"
Cohesion: 0.14
Nodes (28): MarketOrderRepository.cs, MarketOrderRepository.cs, GetAllByDefinition(), Get(), GetAll(), NotImplementedException(), Update(), Perpetuum.Services.MarketEngine (+20 more)

### Community 48 - "Entity (Community 48)"
Cohesion: 0.07
Nodes (28): TransportAssignment.Helpers.cs, CleanUpExpiredAssignmentsAsync(), CleanUpExpiredAssignments(), CharacterDeleted(), GetRunningTransportAssignments(), GetMaxOwnedAssignments(), GetOrCreateTransportStorage(), CancelWaitingTransportAssignment() (+20 more)

### Community 53 - "Entity (Community 53)"
Cohesion: 0.07
Nodes (27): PrivateCorporation.cs, StartVote(), RemoveMember(), SetVoteTopic(), SendInsuranceList(), Perpetuum.Groups.Corporations, OnMemberRemoved(), PayOut() (+19 more)

### Community 52 - "Entity (Community 52)"
Cohesion: 0.15
Nodes (27): PBSInterfaces.cs, PBSInterfaces.cs, SendNodeDead(), Perpetuum.Zones.PBS, ModifyConstructionLevel(), return(), IPBSFeedable, IPBSCorePump (+19 more)

### Community 49 - "Entity (Community 49)"
Cohesion: 0.15
Nodes (27): MissionProcessorAdvanceTarget.cs, MissionProcessorAdvanceTarget.cs, dictionaryBuilder(), AddToFinishedMissions(), AdvanceBonusInGang(), catch(), MissionTargetAdvanced(), MissionTargetAdvancedSingle() (+19 more)

### Community 50 - "Entity (Community 50)"
Cohesion: 0.07
Nodes (27): ProximityDevice.cs, GetProbeRegistrationInfo(), GetAllPossibleMembersToInfom(), GetNoticedUnits(), GetDespawnHelper(), OnEnterZone(), OnInsertToDb(), OnUpdate() (+19 more)

### Community 51 - "Entity (Community 51)"
Cohesion: 0.07
Nodes (27): ZoneSession.cs, ZoneSession(), WritePacketLog(), WriteLocalChatLog(), WriteFQLog(), while(), using(), UpdateLogout() (+19 more)

### Community 58 - "Entity (Community 58)"
Cohesion: 0.08
Nodes (26): ChannelManager.cs, GetAllChannels(), DiscordPayload, DiscordPinnableMessage(), UnBan(), while(), Talk(), SetPassword() (+18 more)

### Community 54 - "Entity (Community 54)"
Cohesion: 0.15
Nodes (26): CorporationDocumentHelper.cs, CorporationDocumentHelper.cs, GetDocumentConfig(), foreach(), GetAmountByType(), GenerateResultFromDocuments(), RemoveViewer(), UnRegisterCharacterFromDocument() (+18 more)

### Community 56 - "Entity (Community 56)"
Cohesion: 0.15
Nodes (26): Prototyper.cs, Prototyper.cs, GetSlotExtensionBonus(), GetAdditiveComponentForTime(), GetFacilityInfo(), GetMaterialExtensionBonus(), RealMaxSlotsPerCharacter(), PerpetuumException() (+18 more)

### Community 55 - "Entity (Community 55)"
Cohesion: 0.15
Nodes (26): BulletinHandler.cs, BulletinHandler.cs, return(), Perpetuum.Groups.Corporations, PerpetuumException(), if(), GetNewBulletinEntries(), IBulletinHandler (+18 more)

### Community 59 - "Entity (Community 59)"
Cohesion: 0.08
Nodes (26): Character.cs, CreateErrorMessage(), Character(), CharacterFactory(), SetExtensions(), RemoveAccountIdFromCache(), SetExtension(), WriteValueToDb() (+18 more)

### Community 60 - "Entity (Community 60)"
Cohesion: 0.08
Nodes (26): Container.cs, TrashItems(), SetLogging(), ToDictionary(), SetItemName(), RemoveItemFromTree(), RemoveItemByDefinition(), RemoveChild() (+18 more)

### Community 57 - "Entity (Community 57)"
Cohesion: 0.08
Nodes (26): Zone.cs, Zone(), OnConnectionAccepted(), OnCharacterDeselected(), LoadUnits(), GetUnit(), OnGangMemberRemoved(), OnGangDisbanded() (+18 more)

### Community 61 - "Entity (Community 61)"
Cohesion: 0.08
Nodes (26): GenxyConverter.cs, Serialize(), CreateDoubleConverter(), ConvertULong(), ConvertStringArray(), return(), HasValue(), Perpetuum.GenXY (+18 more)

### Community 62 - "Entity (Community 62)"
Cohesion: 0.08
Nodes (25): SAP.cs, GetCorporationTopScores(), AppendPlayerTopScoresToPacket(), BuildSAPInfoPacket(), GetCorporationScores(), SendSapInfoPacketToPlayers(), ToStabilityAffectingEvent(), GetPlayerTopScores() (+17 more)

### Community 63 - "Entity (Community 63)"
Cohesion: 0.16
Nodes (25): NPCBossInfo.cs, NPCBossInfo.cs, SendMessage(), Perpetuum.Zones.NpcSystem, PublishMessage(), return(), OnSafeDespawn(), OnRespawn() (+17 more)

### Community 65 - "Entity (Community 65)"
Cohesion: 0.08
Nodes (25): SeasonWizardViewModel.cs, OnRecurrenceGapDaysChanged(), OnStartTimeTextChanged(), OnNameChanged(), OnStartTimeChanged(), TryParseHHmm(), AddTierRow(), AddObjectiveRow() (+17 more)

### Community 64 - "Entity (Community 64)"
Cohesion: 0.08
Nodes (25): RandomMissionTarget.cs, TryCopyQuantityFromPrimaryLink(), SetTargetPosition_RandomTarget(), SetSecondaryDefinitionFromMissionItemsPool(), TryCopyDefinitionFromPrimaryLinkedTarget(), PerpetuumException(), if(), Log() (+17 more)

### Community 67 - "Entity (Community 67)"
Cohesion: 0.08
Nodes (25): ProductionInProgress.cs, WriteLog(), GetCorporationPaidProductionsByCharacter(), Factory(), GetByCharacter(), GetByCorporation(), CreateProductionInProgressFromRecord(), cast() (+17 more)

### Community 66 - "Entity (Community 66)"
Cohesion: 0.08
Nodes (25): Entity.cs, RemoveChild(), OnUpdateToDb(), Perpetuum.EntityFramework, RebuildTree(), ToString(), SetMaxHealth(), switch() (+17 more)

### Community 68 - "Entity (Community 68)"
Cohesion: 0.08
Nodes (24): MissionAdministrator.cs, TryCreateMission(), RunningMissionsCount(), RunningMissionList(), StartMission(), GetBonusMultiplierForMissionStart(), FindMissionInProgressByMissionId(), FindMissionInProgressByMissionGuid() (+16 more)

### Community 69 - "Entity (Community 69)"
Cohesion: 0.08
Nodes (24): SeasonDetailViewModel.cs, AddObjective(), Activate(), AddLeaderboardReward(), SeasonDetailViewModel(), return(), RemoveTier(), SaveGeneral() (+16 more)

### Community 73 - "Entity (Community 73)"
Cohesion: 0.16
Nodes (24): PBSObject.cs, PBSObject.cs, OnConnectionCreated(), if(), GetDebugInfo(), ModifyConstructionLevel(), SendNodeUpdate(), OnUpdateToDb() (+16 more)

### Community 70 - "Entity (Community 70)"
Cohesion: 0.16
Nodes (24): IndustrialAI.cs, IndustrialAI.cs, if(), FindNewAttackPositionAsync(), foreach(), GetValidLocks(), RunModules(), IsLockValidTarget() (+16 more)

### Community 71 - "Entity (Community 71)"
Cohesion: 0.16
Nodes (24): PlantHandler.cs, PlantHandler.cs, SetSpeedHigh(), ProcessPlants(), ScanZone(), ResetState(), GetNewArea(), Factory() (+16 more)

### Community 72 - "Entity (Community 72)"
Cohesion: 0.16
Nodes (24): GuardTests.cs, GuardTests.cs, ThrowIfGreater_throws_only_when_strictly_greater(), ThrowIfGreaterOrEqual_throws_at_and_above_the_comparer(), ThrowIfLess_throws_only_when_strictly_less(), ThrowIfLessOrEqual_throws_at_and_below_the_comparer(), ThrowIfNull_throws_on_null_and_returns_the_value_otherwise(), ThrowIfNotType_returns_the_cast_value_and_rejects_the_wrong_type() (+16 more)

### Community 80 - "Entity (Community 80)"
Cohesion: 0.09
Nodes (23): MissionHandler.cs, MissionNew(), MissionUpdateOnTileChange(), MissionAdvanceGroupOrder(), Perpetuum.Services.MissionEngine, while(), InitMissions(), GetTargetsByProgressUpdate() (+15 more)

### Community 81 - "Entity (Community 81)"
Cohesion: 0.17
Nodes (23): IChannelManager.cs, IChannelManager.cs, PinnedAnnouncement(), LeaveChannel(), LeaveAllChannels(), Perpetuum.Services.Channels, JoinChannel(), GetPublicChannels() (+15 more)

### Community 76 - "Entity (Community 76)"
Cohesion: 0.17
Nodes (23): WeaponModule.cs, WeaponModule.cs, DoAction(), DealDamageToPosition(), DoDamageToPosition(), CheckAccuracy(), UpdateProperty(), PerpetuumException() (+15 more)

### Community 77 - "Entity (Community 77)"
Cohesion: 0.09
Nodes (23): CombatAI.cs, FillModuleActivators(), Enter(), FindNewAttackPositionAsync(), FindNewAttackPosition(), return(), IsValidAttackPosition(), IsLockValidTarget() (+15 more)

### Community 75 - "Entity (Community 75)"
Cohesion: 0.17
Nodes (23): RoamingStates.cs, RoamingStates.cs, Update(), OnEnter(), OnExit(), NullRoamingState(), OnSpawned(), GetAllMembers() (+15 more)

### Community 79 - "Entity (Community 79)"
Cohesion: 0.09
Nodes (23): RobotComponent.cs, RobotComponent(), IsValidSlotTo(), MakeSlotFree(), Perpetuum.Robots, CanEquipModule(), AcceptVisitor(), CanChangeModule() (+15 more)

### Community 78 - "Entity (Community 78)"
Cohesion: 0.17
Nodes (23): VoteHandler.cs, VoteHandler.cs, VoteEntry, values(), Vote(), VoteCount(), cast(), GetMyOpenVotes() (+15 more)

### Community 74 - "Entity (Community 74)"
Cohesion: 0.17
Nodes (23): GenerateMissionSpots.cs, GenerateMissionSpots.cs, ArgumentOutOfRangeException(), AccuracyInfo, InitPoints(), foreach(), if(), GenerateMissionSpots() (+15 more)

### Community 91 - "Entity (Community 91)"
Cohesion: 0.09
Nodes (22): CorporateHangar.cs, CheckAccessAndThrowIfFailed(), catch(), CollectHangarRentAsync(), CollectHangarRent(), AddLogEntry(), AcceptVisitor(), AddItem() (+14 more)

### Community 90 - "Entity (Community 90)"
Cohesion: 0.18
Nodes (22): MarketHandler.cs, MarketHandler.cs, GetWorldAveragePriceByTrades(), HandleGetAveragePriceByMarket(), HandleInsertAveragePrice(), HandleGetWorldAveragePriceByTrades(), GetPriceCollectorByMarket(), GetAveragePriceByMarket() (+14 more)

### Community 89 - "Entity (Community 89)"
Cohesion: 0.09
Nodes (22): InsuranceHelper.cs, select(), RemoveAll(), Perpetuum.Services.Insurance, LoadInsurancePrices(), IsPrivateInsured(), InsuranceList(), GetInsuranceState() (+14 more)

### Community 88 - "Entity (Community 88)"
Cohesion: 0.09
Nodes (22): ActiveModule.cs, UpdateRelatedProperties(), UpdateAllProperties(), Unequip(), SendAmmoUpdatePacketToPlayer(), switch(), ToDictionary(), Perpetuum.Modules (+14 more)

### Community 87 - "Entity (Community 87)"
Cohesion: 0.09
Nodes (22): ProductionProcessor.cs, IsProducible(), GetFacility(), InitLoadFacilities(), if(), InitProductionDescriptions(), ForceEndProduction(), EmptyNextRoundProduction() (+14 more)

### Community 84 - "Entity (Community 84)"
Cohesion: 0.09
Nodes (22): PBSEffectNode.cs, PBSEffectNode(), OnUpdate(), OnWarmUpCycle(), OnUpdateToDb(), ToDictionary(), PostCoreSubtract(), Perpetuum.Zones.PBS.EffectNodes (+14 more)

### Community 86 - "Entity (Community 86)"
Cohesion: 0.09
Nodes (22): ResearchLab.cs, ResearchQuery(), ReturnReservedItems(), StartResearch(), RealMaxSlotsPerCharacter(), OnDeleteFromDb(), MoveItemsToStorage(), Perpetuum.Services.ProductionEngine.Facilities (+14 more)

### Community 85 - "Entity (Community 85)"
Cohesion: 0.09
Nodes (22): Player.cs, using(), UpdateVisibility(), switch(), SetCombatState(), SendError(), SaveCombatLog(), RemoveInvulnerableEffect() (+14 more)

### Community 83 - "Entity (Community 83)"
Cohesion: 0.18
Nodes (22): TerrainUpdateMonitor.cs, TerrainUpdateMonitor.cs, TileUpdateInfo(), UnsubscribeLayerUpdatedEvents(), OnLayerAreaUpdated(), Notify(), IntersectsWith(), OnAreaUpdated() (+14 more)

### Community 82 - "Entity (Community 82)"
Cohesion: 0.18
Nodes (22): MineralNode.cs, MineralNode.cs, SetValue(), OnExpired(), Perpetuum.Zones.Terrains.Materials.Minerals, OnUpdated(), GetValue(), GetNearestMineralPosition() (+14 more)

### Community 102 - "Entity (Community 102)"
Cohesion: 0.10
Nodes (21): UnitExtensions.cs, SpreadAssistThreatToNpcs(), SendPacketToWitnessPlayers(), Perpetuum.Units, KillAll(), IsCoreFull(), IsPlayer(), IsPlaceableOutsideOfDockingbaseRange() (+13 more)

### Community 101 - "Entity (Community 101)"
Cohesion: 0.10
Nodes (21): PBSObjectHelper.cs, _pbsUnit_Dead(), PBSObjectHelper(), OnSave(), OnUnitDamageTaken(), OnUpdate(), lock(), Init() (+13 more)

### Community 98 - "Entity (Community 98)"
Cohesion: 0.10
Nodes (21): MainViewModel.cs, InitializeLookupsAsync(), EconomySinkRepository(), EquipmentSetRepository(), foreach(), SeasonRepository(), PackageRepository(), MainViewModel() (+13 more)

### Community 100 - "Entity (Community 100)"
Cohesion: 0.19
Nodes (21): SeasonExporter.cs, SeasonExporter.cs, while(), var(), return(), Perpetuum.AdminTool.Export, ExportAsync(), CollectSetMemberDefsAsync() (+13 more)

### Community 99 - "Entity (Community 99)"
Cohesion: 0.10
Nodes (21): TerrainExtensions.cs, while(), updater(), UpdateAreaFromPacket(), PutPlant(), Perpetuum.Zones.Terrains, GetRandomPassablePosition(), GetPlantPositionsInArea() (+13 more)

### Community 97 - "Entity (Community 97)"
Cohesion: 0.10
Nodes (21): MissionDataCache.cs, SetTriggeredMissions(), ResetMissionDataCache(), PerpetuumException(), MissionDataCache(), InitMissionResolveInfos(), InitGeoscanDocuments(), InitMissionConstants() (+13 more)

### Community 94 - "Entity (Community 94)"
Cohesion: 0.19
Nodes (21): IAccountManager.cs, IAccountManager.cs, PackageGenerateAll(), InsertExtensionRemoveLog(), InsertPenaltyPoint(), LogTransaction(), UnlockEpAndReset(), GetWallet() (+13 more)

### Community 96 - "Entity (Community 96)"
Cohesion: 0.10
Nodes (21): Item.cs, UnstackAll(), while(), UpdateRelatedProperties(), return(), PropertyModifierCollectionFactory(), OnPropertyChanged(), Perpetuum.Items (+13 more)

### Community 95 - "Entity (Community 95)"
Cohesion: 0.10
Nodes (21): MissionTargetRewardCalculator.cs, Visit_MissionTarget_RND_use_switch(), Visit_RandomMissionTarget(), Visit_MissionTarget_RND_use_itemsupply(), Visit_MissionTarget_RND_scan_mineral(), Visit_MissionTarget_RND_pop_npc(), Visit_MissionTarget_RND_massproduce(), Visit_MissionTarget_RND_research() (+13 more)

### Community 93 - "Entity (Community 93)"
Cohesion: 0.10
Nodes (21): CoreUseHandler.cs, WarmUpCoreUserNodeState(), VisitEnergyState(), VisitWarmUpState(), VisitActiveState(), return(), IEnergyStateFactory, Init() (+13 more)

### Community 92 - "Entity (Community 92)"
Cohesion: 0.10
Nodes (21): MissionAdministrator.cs, UpdateExpiredMissions(), SpawnStartItemsForConfigMissions(), UpdateExpiredBonus(), SetMissionBonus(), LoadMissionBonuses(), if(), MissionExpireCycle() (+13 more)

### Community 104 - "Entity (Community 104)"
Cohesion: 0.19
Nodes (20): Robot.Locking.cs, Robot.Locking.cs, UnsubscribeLockEvents(), ResetLocks(), SubscribeLockEvents(), SetPrimaryLock(), Perpetuum.Robots, IsInLockingRange() (+12 more)

### Community 103 - "Entity (Community 103)"
Cohesion: 0.10
Nodes (20): PBSTurret.cs, TakeOver(), SendNodeUpdate(), ToDictionary(), SetOnlineStatus(), OnUpdateToDb(), OnEnterZone(), OnDead() (+12 more)

### Community 105 - "Entity (Community 105)"
Cohesion: 0.10
Nodes (20): Channel.cs, Equals(), CheckPasswordAndThrowIfMismatch(), CheckRoleAndThrowIfFailed(), CreateNotificationMessage(), Perpetuum.Services.Channels, RemoveMember(), IsOnline() (+12 more)

### Community 108 - "Entity (Community 108)"
Cohesion: 0.10
Nodes (20): MissionHelper.cs, UpdateMissionStructure(), ReadMissionInProgressByGuid(), RenumberDisplayOrders(), PlaceRandomPoint(), MissionHelper, InsertDynamicArtifacts(), MissionAdvanceDockInTarget() (+12 more)

### Community 107 - "Entity (Community 107)"
Cohesion: 0.10
Nodes (20): CombatDroneAI.cs, WriteLog(), Update(), UpdateHostile(), ToRetreatCombatDroneAI(), ToEscortCombatDroneAI(), ReturnToHomePosition(), SelectPrimaryTarget() (+12 more)

### Community 106 - "Entity (Community 106)"
Cohesion: 0.10
Nodes (20): TransportAssignment.cs, ToString(), ToDictionary(), TakeCollateral(), ToPrivateDictionary(), SendCommandWithTransportAssignmentsAndContainer(), PerpetuumException(), RetrieveToBasePublicContainer() (+12 more)

### Community 109 - "Entity (Community 109)"
Cohesion: 0.11
Nodes (19): NatureCube.cs, Equals(), CorrectOnly(), CubeAction(), DamageWallOnTile(), return(), Perpetuum.Zones.Terrains, IsCloserThan() (+11 more)

### Community 112 - "Entity (Community 112)"
Cohesion: 0.20
Nodes (19): HarvesterModule.cs, HarvesterModule.cs, HarvesterModule(), GenerateHeat(), foreach(), DoHarvesting(), ConsumeAmmo(), AddProperty() (+11 more)

### Community 111 - "Entity (Community 111)"
Cohesion: 0.20
Nodes (19): Gang.cs, Gang.cs, ToString(), ToDictionary(), RemoveMember(), if(), IsMember(), Perpetuum.Groups.Gangs (+11 more)

### Community 110 - "Entity (Community 110)"
Cohesion: 0.20
Nodes (19): MarketHelper.cs, MarketHelper.cs, RemoveItemsByCategoryFlags(), Perpetuum.Services.MarketEngine, RemoveAll(), LoadDefaultMarketsToDictionary(), Init(), InsertGammaPlasmaOrders() (+11 more)

### Community 113 - "Entity (Community 113)"
Cohesion: 0.20
Nodes (19): UpnpNatDevice.cs, UpnpNatDevice.cs, CreatePortMapAsync(), catch(), GetAllMappingsAsync(), GetExternalIPAsync(), GetGenericMappingAsync(), GetSpecificMappingAsync() (+11 more)

### Community 121 - "Entity (Community 121)"
Cohesion: 0.20
Nodes (19): MessageSender.cs, MessageSender.cs, lock(), CorporationMessageSender(), foreach(), if(), Enqueue(), ProcessMessageQueue() (+11 more)

### Community 120 - "Entity (Community 120)"
Cohesion: 0.11
Nodes (19): PBSHelper.cs, if(), foreach(), HandleDockingBaseDead(), GetCapsuleDefinitionByPBSObjectDefinition(), DropLootToZoneFromBaseItems(), CheckZoneForDeployment(), DoTerraformProtectionForEgg() (+11 more)

### Community 119 - "Entity (Community 119)"
Cohesion: 0.20
Nodes (19): BandwidthHandler.cs, BandwidthHandler.cs, UseRemoteChannel(), while(), ReleaseRemoteChannel(), Perpetuum.Zones.RemoteControl, ProcessReleasedChannels(), ProcessNewChannels() (+11 more)

### Community 118 - "Entity (Community 118)"
Cohesion: 0.11
Nodes (19): PBSHighwayNode.cs, TryCollectCoreConsumption(), Perpetuum.Zones.PBS.HighwayNode, ToDictionary(), return(), OnUpdate(), OnDead(), OnOnlineStatusChanged() (+11 more)

### Community 117 - "Entity (Community 117)"
Cohesion: 0.11
Nodes (19): Mission.cs, ToDictionary(), MatchStandingToLevel(), RandomMission(), Perpetuum.Services.MissionEngine.Missions, GetTypeRelatedExtensionBonus(), GetHitMitigationBonus(), GetPossibleSuccessorMissionIds() (+11 more)

### Community 116 - "Entity (Community 116)"
Cohesion: 0.20
Nodes (19): ZoneChangeModule.cs, ZoneChangeModule.cs, using(), Perpetuum.RequestHandlers.Zone.Containers, GetPlayer(), OnCompleted(), HandleRequest(), EquipChange() (+11 more)

### Community 115 - "Entity (Community 115)"
Cohesion: 0.27
Nodes (19): FieldContainer.cs, FieldContainer.cs, FieldContainer.cs, SendPacketToLooters(), PinCodePacketBuilder(), SendLootListToLooters(), PutLoots(), OnEnterZone() (+11 more)

### Community 114 - "Entity (Community 114)"
Cohesion: 0.20
Nodes (19): ItemExtensions.cs, ItemExtensions.cs, using(), StackMany(), Unpack(), UnpackMany(), Perpetuum.Items, Repair() (+11 more)

### Community 122 - "Entity (Community 122)"
Cohesion: 0.20
Nodes (19): SteamHelper.cs, SteamHelper.cs, UnixTimeStampToDateTime(), SteamEncryptedAppTicket_GetUserVariableData(), SteamEncryptedAppTicket_GetTicketIssueTime(), SteamEncryptedAppTicket_GetTicketAppID(), SteamEncryptedAppTicket_GetTicketSteamID(), SteamEncryptedAppTicket_BUserIsVacBanned() (+11 more)

### Community 136 - "Entity (Community 136)"
Cohesion: 0.11
Nodes (18): NewRobotDialog.xaml.cs, PickCategoryMain_Click(), PickPrototypeCategory_Click(), PickPrototypeAttribute_Click(), PickCategoryInventory_Click(), PickCalibrationCategory_Click(), PickCategoryHead_Click(), PickCategoryChassis_Click() (+10 more)

### Community 137 - "Entity (Community 137)"
Cohesion: 0.22
Nodes (18): UnitDespawnHelper.cs, UnitDespawnHelper.cs, Create(), ApplyDespawnEffect(), Cancel(), CancellableDespawnHelper(), Perpetuum.Units, HasEffectOrPending() (+10 more)

### Community 135 - "Entity (Community 135)"
Cohesion: 0.22
Nodes (18): StabilityEffectMessage.cs, StabilityEffectMessage.cs, WithSapEntityID(), WithOverrideRelations(), WithPoints(), WithSapDefinition(), StabilityAffectingEvent, IsSystemGenerated() (+10 more)

### Community 134 - "Entity (Community 134)"
Cohesion: 0.27
Nodes (18): ILootItemRepository.cs, ILootItemRepository.cs, ILootItemRepository.cs, Update(), IsEmpty(), ILootItemRepository, GetByDefinition(), DeleteAll() (+10 more)

### Community 133 - "Entity (Community 133)"
Cohesion: 0.11
Nodes (18): MineralLayer.cs, RemoveNode(), Update(), Perpetuum.Zones.Terrains.Materials.Minerals, IsNPCSpawningOre(), GetNodesWithinRange(), GetNearestNode(), GetNode() (+10 more)

### Community 129 - "Entity (Community 129)"
Cohesion: 0.22
Nodes (18): PlantInfo.cs, PlantInfo.cs, SetGroundType(), PlantInfo, return(), Perpetuum.Zones.Terrains.Materials.Plants, UnHealPlant(), SetPlant() (+10 more)

### Community 132 - "Entity (Community 132)"
Cohesion: 0.11
Nodes (18): NewRobotDialogViewModel.cs, SeedTranslations(), Perpetuum.AdminTool.ViewModels, OnCloneLegChanged(), OnCloneSourceChanged(), OnCloneInventoryChanged(), NewRobotDialogViewModel(), OnCloneChassisChanged() (+10 more)

### Community 131 - "Entity (Community 131)"
Cohesion: 0.22
Nodes (18): FileSystem.cs, FileSystem.cs, WriteAllBytes(), ToString(), WriteAllLines(), ReadAllLines(), MoveFile(), Perpetuum.IO (+10 more)

### Community 130 - "Entity (Community 130)"
Cohesion: 0.11
Nodes (18): MessageBuilder.cs, WithOk(), WithEmpty(), ToOnlineCharacters(), WithException(), ToCharacter(), ToAccount(), SetExtraInfo() (+10 more)

### Community 138 - "Entity (Community 138)"
Cohesion: 0.11
Nodes (18): ZoneMissionTarget.cs, AddToDictionary(), AddDirectPresenceToPosition(), Perpetuum.Services.MissionEngine.MissionTargets, SpawnNpcOnSuccess(), SendReportToMissionEngine(), OnPresenceExpired(), IsZoneOrPositionValid() (+10 more)

### Community 140 - "Entity (Community 140)"
Cohesion: 0.11
Nodes (18): ValueTypeExtensions.cs, while(), ToFixedFloat(), unchecked(), ToInt(), ToBool(), RotateLeft(), SplitIntoChunks() (+10 more)

### Community 139 - "Entity (Community 139)"
Cohesion: 0.22
Nodes (18): StrongholdPlayerStateManager.cs, StrongholdPlayerStateManager.cs, using(), transaction(), SendMessage(), StrongholdPlayerStateManager(), SendRemovalMessage(), Perpetuum.Services.Strongholds (+10 more)

### Community 128 - "Entity (Community 128)"
Cohesion: 0.22
Nodes (18): BaseAI.cs, BaseAI.cs, Update(), WriteLog(), ToGatheringIndustrialDroneAI(), RunModules(), ToEscortIndustrialDroneAI(), ToAggressorAI() (+10 more)

### Community 125 - "Entity (Community 125)"
Cohesion: 0.11
Nodes (18): Npc.cs, HandleNpcDead(), GetDebugInfo(), foreach(), GetTagger(), UpdateVisibility(), Tag(), UpdateUnitVisibility() (+10 more)

### Community 127 - "Entity (Community 127)"
Cohesion: 0.22
Nodes (18): MissionBonus.cs, MissionBonus.cs, ToString(), Timeout(), SaveToDb(), return(), SendUpdateToClient(), GetKey() (+10 more)

### Community 126 - "Entity (Community 126)"
Cohesion: 0.22
Nodes (18): SapStateAnnouncer.cs, SapStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), switch(), UpdateState(), SapStateAnnouncer(), if(), IsUpdatable() (+10 more)

### Community 124 - "Entity (Community 124)"
Cohesion: 0.22
Nodes (18): ItemExporter.cs, ItemExporter.cs, while(), VarName(), Perpetuum.AdminTool.Export, ExportAsync(), if(), foreach() (+10 more)

### Community 123 - "Entity (Community 123)"
Cohesion: 0.22
Nodes (18): InterzoneGroup.cs, InterzoneGroup.cs, Update(), UpdatePresence(), ToString(), OnPresenceExpired(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzoneGroup() (+10 more)

### Community 145 - "Entity (Community 145)"
Cohesion: 0.12
Nodes (17): TerraformingOperation.cs, GetSlopeFromBuffer(), CalculateSlopeByAltitude(), CheckOneTileForSlope(), for(), VisitSingleTileTerraformingOperation(), VisitBlurTerraformingOperation(), TryDoOperationAndCheckAffectedBySlope() (+9 more)

### Community 144 - "Entity (Community 144)"
Cohesion: 0.23
Nodes (17): Repair.cs, Repair.cs, return(), Repair, RepairItems(), QueryPrices(), GetRepairRatio(), if() (+9 more)

### Community 143 - "Entity (Community 143)"
Cohesion: 0.12
Nodes (17): SupportAI.cs, Update(), ToAggressorAI(), ScoreCandidate(), SnapshotFriendlyPositions(), SelectSupportTarget(), Perpetuum.Zones.NpcSystem.AI, HasLineOfSight() (+9 more)

### Community 142 - "Entity (Community 142)"
Cohesion: 0.23
Nodes (17): MissionVisitor.cs, MissionVisitor.cs, SelectRewards(), VisitRandomMission(), VisitMission(), MissionRewardItemSelector(), if(), MissionRewardCalculator() (+9 more)

### Community 141 - "Entity (Community 141)"
Cohesion: 0.23
Nodes (17): IEntityRepository.cs, IEntityRepository.cs, Update(), LoadTree(), Load(), LoadRawTree(), LoadByOwner(), IEntityRepository (+9 more)

### Community 146 - "Entity (Community 146)"
Cohesion: 0.31
Nodes (17): LootItemRepository.cs, LootItemRepository.cs, LootItemRepository.cs, LootItemRepository, IsEmpty(), if(), LootItem(), Add() (+9 more)

### Community 152 - "Entity (Community 152)"
Cohesion: 0.23
Nodes (17): RemoteControllerModule.cs, RemoteControllerModule.cs, CreateAndConfigureRcu(), CloseAllChannels(), AddProperty(), ConsumeAmmo(), Perpetuum.Modules, if() (+9 more)

### Community 151 - "Entity (Community 151)"
Cohesion: 0.23
Nodes (17): Annotations.cs, Annotations.cs, UsedImplicitlyAttribute(), PublicAPIAttribute(), PathReferenceAttribute(), NotifyPropertyChangedInvocatorAttribute(), Perpetuum, LocalizationRequiredAttribute() (+9 more)

### Community 153 - "Entity (Community 153)"
Cohesion: 0.23
Nodes (17): AStarFinder.cs, AStarFinder.cs, FindPath(), AStarFinder(), CompareTo(), Backtrace(), AStarLimited(), while() (+9 more)

### Community 154 - "Entity (Community 154)"
Cohesion: 0.23
Nodes (17): UseLotteryItem.cs, UseLotteryItem.cs, HandleCalibrationTemplateItem(), HandleRespecToken(), HandlePaint(), HandleLottery(), HandleRequest(), LogOpen() (+9 more)

### Community 155 - "Entity (Community 155)"
Cohesion: 0.12
Nodes (17): Container.cs, RelocateItems(), RelocateItem(), ReloadItems(), if(), foreach(), AddLogEntry(), catch() (+9 more)

### Community 147 - "Entity (Community 147)"
Cohesion: 0.12
Nodes (17): Market.cs, if(), GetDockingBase(), GetTaxChangeLogger(), ForceInsertAveragePrice(), MarketTaxHelper(), InsertVendorSellOrder(), IsPlayerControlledMarketTax() (+9 more)

### Community 149 - "Entity (Community 149)"
Cohesion: 0.12
Nodes (17): ProductionHelper.cs, CheckReprocessCondition(), DeleteAllComponentsFromSql(), ReserveComponents_noSQL(), ProductionLogList(), SearchForAvailableComponents(), ProductionLogInsert(), LoadStorageEid() (+9 more)

### Community 148 - "Entity (Community 148)"
Cohesion: 0.12
Nodes (17): EntitiesViewModel.cs, foreach(), EntitiesViewModel(), CanExport(), ExportEntityAsync(), ApplySelectedCategoryToCurrentRow(), OnIsLoadingChanged(), OnFilterTextChanged() (+9 more)

### Community 150 - "Entity (Community 150)"
Cohesion: 0.12
Nodes (17): CoreUseHandler.cs, OnWarmUpCycle(), if(), OnUpdate(), OnActiveCycle(), GetCoreDemand(), CoreUseHandler(), Enter() (+9 more)

### Community 159 - "Entity (Community 159)"
Cohesion: 0.24
Nodes (16): PBSEffectSupplier.cs, PBSEffectSupplier.cs, Perpetuum.Zones.PBS.EffectNodes, PBSEffectSupplier, WriteLog(), Update(), OnEnterZone(), OnConnectionDeleted() (+8 more)

### Community 158 - "Entity (Community 158)"
Cohesion: 0.12
Nodes (16): StreamExtensions.cs, ContainsIgnoreCase(), CancelAfter(), LogError(), GetXmlElementText(), Delay(), HasFlag(), WhenAll() (+8 more)

### Community 157 - "Entity (Community 157)"
Cohesion: 0.24
Nodes (16): DynamicPresence.cs, DynamicPresence.cs, Perpetuum.Zones.NpcSystem.Presences, OnPresenceExpired(), OnFlockRemoved(), OnUpdate(), OnFlockAllMembersDead(), foreach() (+8 more)

### Community 161 - "Entity (Community 161)"
Cohesion: 0.12
Nodes (16): DrillerModule.cs, using(), Perpetuum.Modules, switch(), UpdateProperty(), OnGathererMaterial(), GenerateHeat(), DrillMineralEventInfo() (+8 more)

### Community 163 - "Entity (Community 163)"
Cohesion: 0.12
Nodes (16): MissionSpotObjects.cs, GetStaticObjectsFromZone(), GetAmountByType(), FromRecord(), GetMissionSpotsFromUnitsOnZone(), SetSelectableSpotAmount(), switch(), Perpetuum.Services.MissionEngine (+8 more)

### Community 164 - "Entity (Community 164)"
Cohesion: 0.24
Nodes (16): SentryTurret.cs, SentryTurret.cs, OnUpdate(), OnAggression(), OnUnitLockStateChanged(), Kill(), UpdateVisibility(), UpdateUnitVisibility() (+8 more)

### Community 167 - "Entity (Community 167)"
Cohesion: 0.12
Nodes (16): NatureCube.cs, CleanPlantOnTile(), Check(), if(), ForEachInCube(), for(), GrowPlants(), ValidateTile() (+8 more)

### Community 166 - "Entity (Community 166)"
Cohesion: 0.24
Nodes (16): OreNPCSpawner.cs, OreNPCSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, CheckState(), CheckReinforcements(), CheckMessage(), ComputeFieldPercentConsumed(), ExpireWave() (+8 more)

### Community 170 - "Entity (Community 170)"
Cohesion: 0.12
Nodes (16): Flock.cs, GetBehavior(), for(), FlockFactory(), foreach(), ToString(), SpawnOriginSelector(), ToDictionary() (+8 more)

### Community 178 - "Entity (Community 178)"
Cohesion: 0.12
Nodes (16): MissionTargetSuccessInfoGenerator.cs, Visit_MissionTarget_RND_fetch_item(), Visit_MissionStructureTarget(), Perpetuum.Services.MissionEngine.MissionTargets, Visit_MissionTarget_RND_drill_mineral(), GenerateFakeInfoUseMissionLocation(), Visit_MissionTarget_RND_loot_definition(), Visit_MissionTarget_RND_kill_definition() (+8 more)

### Community 177 - "Entity (Community 177)"
Cohesion: 0.12
Nodes (16): CorporationDocument.cs, WriteBody(), UpdateOwnerToSql(), SetBody(), Rent(), SetRegistration(), GetRegisteredMembers(), CreateNewToSql() (+8 more)

### Community 172 - "Entity (Community 172)"
Cohesion: 0.12
Nodes (16): VolumeWrapperContainer.cs, AddItem(), AcceptVisitor(), VolumeWrapperContainer, ToDictionary(), IsDeleteAllowed(), ClearAssignmentId(), GetAssignmentInfo() (+8 more)

### Community 171 - "Entity (Community 171)"
Cohesion: 0.33
Nodes (16): LootItemBuilder.cs, LootItemBuilder.cs, LootItemBuilder.cs, SetRepackaged(), LootItem(), Build(), if(), Create() (+8 more)

### Community 169 - "Entity (Community 169)"
Cohesion: 0.24
Nodes (16): SessionlessPlayerTimeout.cs, SessionlessPlayerTimeout.cs, PopulateNewSessionlessPlayers(), Perpetuum.Zones, if(), PlayerTimeout(), SessionlessPlayerTimeout(), RemoveFromZone() (+8 more)

### Community 168 - "Entity (Community 168)"
Cohesion: 0.24
Nodes (16): MissionProcessor.cs, MissionProcessor.cs, SendRunningMissionList(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, NpcPresenceExpired(), RunningMissionList(), AbortMissionByRequest(), ServerAddsParticipant() (+8 more)

### Community 173 - "Entity (Community 173)"
Cohesion: 0.24
Nodes (16): LargeDrillerModule.cs, LargeDrillerModule.cs, DrillMineralEventInfo(), CreateBeam(), CheckEnablerEffect(), DoExtractMinerals(), LargeDrillerModule(), GenerateHeat() (+8 more)

### Community 174 - "Entity (Community 174)"
Cohesion: 0.24
Nodes (16): IndustrialDrone.cs, IndustrialDrone.cs, OnUnitLockStateChanged(), IsHostileFor(), IsHostile(), OnBeforeRemovedFromZone(), using(), Save() (+8 more)

### Community 175 - "Entity (Community 175)"
Cohesion: 0.12
Nodes (16): ZoneDrawStatMap.cs, CreatePlantMap(), CreateAndSave(), CreateAltitudeBitmap(), CreateMissionMapByLevels(), if(), for(), foreach() (+8 more)

### Community 176 - "Entity (Community 176)"
Cohesion: 0.24
Nodes (16): IFileSystem.cs, IFileSystem.cs, AppendAllText(), AppendAllLines(), MoveFile(), Exists(), IFileSystem, GetFiles() (+8 more)

### Community 165 - "Entity (Community 165)"
Cohesion: 0.24
Nodes (16): MarketOrder.cs, MarketOrder.cs, GetBaseEid(), Cancel(), Factory(), ToString(), Perpetuum.Services.MarketEngine, ToDictionary() (+8 more)

### Community 162 - "Entity (Community 162)"
Cohesion: 0.24
Nodes (16): ZoneRelicManager.cs, ZoneRelicManager.cs, ZoneRelicManager(), Update(), MakeRelic(), foreach(), if(), GetNextRelicType() (+8 more)

### Community 156 - "Entity (Community 156)"
Cohesion: 0.24
Nodes (16): LootService.cs, LootService.cs, LootService, LoadIntrusionLootInfos(), LootGeneratorItemInfo(), LoadNpcLootInfosFromDb(), GetFlockLootInfos(), foreach() (+8 more)

### Community 160 - "Entity (Community 160)"
Cohesion: 0.24
Nodes (16): FastRandom.cs, FastRandom.cs, NextByte(), for(), if(), FastRandom(), NextLong(), NextDouble() (+8 more)

### Community 209 - "Entity (Community 209)"
Cohesion: 0.13
Nodes (15): SeasonChanges.cs, BuildUpdateTier(), BuildUpdate(), BuildUpdateLeaderboardReward(), BuildUpdateObjective(), BuildInsertTier(), BuildInsertLeaderboardReward(), BuildDeleteObjective() (+7 more)

### Community 210 - "Entity (Community 210)"
Cohesion: 0.26
Nodes (15): WeatherService.cs, WeatherService.cs, WeatherInfo(), WeatherService(), Update(), GetCurrentWeather(), for(), GetRandomWeather() (+7 more)

### Community 207 - "Entity (Community 207)"
Cohesion: 0.13
Nodes (15): EffectBuilder.cs, Factory(), EnableModifiers(), WithRadiusModifier(), WithCorporationEid(), WithRadius(), WithPropertyModifiers(), WithDurationModifier() (+7 more)

### Community 206 - "Entity (Community 206)"
Cohesion: 0.13
Nodes (15): FlocksViewModel.cs, SaveAll(), TryAddNew(), SuggestNextPresenceId(), ResolveEntityName(), Perpetuum.AdminTool.ViewModels, ReloadAsync(), RemoveSelected() (+7 more)

### Community 191 - "Entity (Community 191)"
Cohesion: 0.24
Nodes (15): Guard.cs, Guard.cs, if(), Equals(), Guard(), exceptionFactory(), ThrowIfTrue(), ThrowIfNullOrEmpty() (+7 more)

### Community 201 - "Entity (Community 201)"
Cohesion: 0.26
Nodes (15): ZoneUnitService.cs, ZoneUnitService.cs, IZoneUnitService, Perpetuum.Zones.ZoneEntityRepositories, RemoveDefaultUnit(), RemoveUnit(), GetAll(), AddDefaultUnit() (+7 more)

### Community 198 - "Entity (Community 198)"
Cohesion: 0.26
Nodes (15): LayerTypeFlags.cs, LayerTypeFlags.cs, ToString(), while(), HasFlag(), for(), Any(), GetLayerTypes() (+7 more)

### Community 197 - "Entity (Community 197)"
Cohesion: 0.13
Nodes (15): SeasonRepository.cs, LoadTop10LeaderboardAsync(), Perpetuum.AdminTool.Seasons, LoadTierDistributionAsync(), LoadObjectivesAsync(), LoadObjectiveCompletionAsync(), LoadParticipantCountAsync(), LoadEquipmentSetsAsync() (+7 more)

### Community 199 - "Entity (Community 199)"
Cohesion: 0.13
Nodes (15): EffectHandler.cs, Apply(), AddEffect(), RemoveEffectsByType(), RemoveEffectsByCategory(), GetEffectByToken(), CanApplyEffect(), EffectPropertyUpdateHelper (+7 more)

### Community 200 - "Entity (Community 200)"
Cohesion: 0.26
Nodes (15): MobileTeleport.cs, MobileTeleport.cs, MobileTeleport(), OnEnterZone(), OnUpdate(), Perpetuum.Zones.Teleporting, SetCooldownInterval(), SetDespawnTime() (+7 more)

### Community 194 - "Entity (Community 194)"
Cohesion: 0.13
Nodes (15): Gate.cs, Rename(), Perpetuum.Zones.Gates, OnRemovedFromZone(), OnEnterZone(), PerpetuumException(), ToDictionary(), Save() (+7 more)

### Community 205 - "Entity (Community 205)"
Cohesion: 0.26
Nodes (15): EconomyInsuranceViewModel.cs, EconomyInsuranceViewModel.cs, CanRecalculate(), QueueSave(), OnIsLoadingChanged(), OnIsRecalculatingChanged(), Perpetuum.AdminTool.ViewModels, UpdateSinkWarning() (+7 more)

### Community 204 - "Entity (Community 204)"
Cohesion: 0.26
Nodes (15): MissionResolveTester.cs, MissionResolveTester.cs, while(), RunTestParallel(), Perpetuum.Services.MissionEngine, LoadTerminalPositions(), if(), Init() (+7 more)

### Community 189 - "Entity (Community 189)"
Cohesion: 0.26
Nodes (15): SparkTeleportHelper.cs, SparkTeleportHelper.cs, foreach(), CreateSparkTeleport(), DeleteAllSparkTeleports(), DeleteAndInform(), GetCostFromSparkTeleports(), GetCommon() (+7 more)

### Community 179 - "Entity (Community 179)"
Cohesion: 0.26
Nodes (15): StringExtensions.cs, StringExtensions.cs, IsNickAllowedForPlayers(), IsEmail(), IsAttributeName(), IsIPv4(), if(), GetLines() (+7 more)

### Community 180 - "Entity (Community 180)"
Cohesion: 0.13
Nodes (15): NpcStateAnnouncer.cs, IsUpdatable(), GetStateMessage(), GetNpcName(), HandleMessage(), GetNpcDef(), for(), BuildTopicFromState() (+7 more)

### Community 183 - "Entity (Community 183)"
Cohesion: 0.26
Nodes (15): BlobEmissionModulatorModule.cs, BlobEmissionModulatorModule.cs, OnError(), if(), ConsumeAmmo(), OnAction(), switch(), UpdateProperty() (+7 more)

### Community 184 - "Entity (Community 184)"
Cohesion: 0.26
Nodes (15): FieldStealthEffectGenerator.cs, FieldStealthEffectGenerator.cs, OnEnterZone(), GetTargetsByPosition(), GetTargetUnits(), if(), foreach(), CheckDeploymentAndThrow() (+7 more)

### Community 188 - "Entity (Community 188)"
Cohesion: 0.13
Nodes (15): AbstractRelicManager.cs, IsSpawnTooClose(), GetNextRelicType(), GetRelicListDictionary(), GetRelicCount(), catch(), Start(), MakeRelic() (+7 more)

### Community 187 - "Entity (Community 187)"
Cohesion: 0.26
Nodes (15): EntityDefaultReader.cs, EntityDefaultReader.cs, Perpetuum.EntityFramework, TryGet(), Init(), LoadAll(), GetEnablerAndRequiredExtensions(), GetByEid() (+7 more)

### Community 186 - "Entity (Community 186)"
Cohesion: 0.13
Nodes (15): ZoneTerraformTest.cs, CheckOneTileBySlope(), foreach(), for(), CalculateSlopeByAltitude(), AreaTestProgramCodeSourceMethod(), Perpetuum.RequestHandlers.Zone, lock() (+7 more)

### Community 185 - "Entity (Community 185)"
Cohesion: 0.13
Nodes (15): AbstractRelic.cs, IsAlive(), GetRelicInfo(), GetPosition(), Init(), Perpetuum.Services.Relics, isLifeSpanExpired(), OnUpdate() (+7 more)

### Community 182 - "Entity (Community 182)"
Cohesion: 0.26
Nodes (15): RobotTemplatesView.xaml.cs, RobotTemplatesView.xaml.cs, OnValidateClick(), OnSaveClick(), OnStructuredEditClick(), OnReloadClick(), if(), OnDeleteClick() (+7 more)

### Community 196 - "Entity (Community 196)"
Cohesion: 0.13
Nodes (15): RobotTemplatesViewModel.cs, RemoveRow(), Perpetuum.AdminTool.ViewModels, OnSelectedRowChanged(), ReloadAsync(), OnFilterTextChanged(), ExportTemplateAsync(), Discard() (+7 more)

### Community 195 - "Entity (Community 195)"
Cohesion: 0.22
Nodes (15): EntityRepository.cs, EntityRepository.cs, if(), EntityRepository(), foreach(), LoadStatsAsync(), LoadAsync(), Load() (+7 more)

### Community 192 - "Entity (Community 192)"
Cohesion: 0.26
Nodes (15): SapAttackerSpawner.cs, SapAttackerSpawner.cs, GetHomePos(), foreach(), FindSpawnPosition(), GetActiveReinforcments(), CleanupAllAttackers(), CheckReinforcements() (+7 more)

### Community 203 - "Entity (Community 203)"
Cohesion: 0.13
Nodes (15): GenxyWriter.cs, WriteLong(), WriteFloatBytes(), WriteEscapedString(), WriteInteger(), WriteDecimal(), ToString(), WriteArray() (+7 more)

### Community 202 - "Entity (Community 202)"
Cohesion: 0.26
Nodes (15): ConnectionStringSupportTests.cs, ConnectionStringSupportTests.cs, Absent_or_blank_input_reports_nothing(), A_reported_keyword_can_be_found_in_the_original_string(), A_quoted_value_containing_the_separator_does_not_invent_a_keyword(), A_string_the_driver_accepts_reports_nothing(), Perpetuum.Tests.Unit, Keywords_that_still_carry_meaning_are_reported_too() (+7 more)

### Community 193 - "Entity (Community 193)"
Cohesion: 0.13
Nodes (15): SparkHelper.cs, GetSpark(), DeactivateSpark(), ConvertCharacterWizardSparkIdToSpark(), GetActiveSparkId(), PerpetuumException(), GetUnlockedSparkData(), Perpetuum.Services.Sparks (+7 more)

### Community 208 - "Entity (Community 208)"
Cohesion: 0.26
Nodes (15): RandomPresence.cs, RandomPresence.cs, RemoveFlock(), SpawnRandomFlock(), Update(), LoadFlocks(), if(), foreach() (+7 more)

### Community 190 - "Entity (Community 190)"
Cohesion: 0.26
Nodes (15): Packet.cs, Packet.cs, Packet(), PutInt(), if(), Perpetuum.Zones, Send(), sizeof() (+7 more)

### Community 181 - "Entity (Community 181)"
Cohesion: 0.26
Nodes (15): ProductionManager.cs, ProductionManager.cs, ProductionManager(), return(), RemovePBSBase(), RefreshPBSFacility(), Update(), Stop() (+7 more)

### Community 221 - "Entity (Community 221)"
Cohesion: 0.14
Nodes (14): EquipmentSetsViewModel.cs, RemoveMember(), OnSelectedSetChanged(), OnThresholdPropertyChanged(), ReloadAsync(), Perpetuum.AdminTool.ViewModels, RenameSet(), EquipmentSetsViewModel() (+6 more)

### Community 224 - "Entity (Community 224)"
Cohesion: 0.14
Nodes (14): TeleportDescriptionBuilder.cs, SetSourceRange(), SetId(), SetListable(), SetActive(), SetLandingSpot(), SetDescription(), SetTargetRange() (+6 more)

### Community 220 - "Entity (Community 220)"
Cohesion: 0.27
Nodes (14): PathFinder.cs, PathFinder.cs, PathFinderDebugHandler(), FindPathAsync(), OnPathFinderDebug(), OnProcessNode(), GetHashCode(), return() (+6 more)

### Community 225 - "Entity (Community 225)"
Cohesion: 0.27
Nodes (14): EntityDefault.cs, EntityDefault.cs, Perpetuum.EntityFramework, GetOrThrow(), if(), GetByName(), GetByEid(), EntityDefault() (+6 more)

### Community 230 - "Entity (Community 230)"
Cohesion: 0.27
Nodes (14): DbQueryTests.cs, DbQueryTests.cs, The_default_timeout_is_thirty_seconds(), Parameters_are_passed_through_by_name(), Perpetuum.Tests.Unit, The_command_type_is_inferred_from_whether_the_text_contains_a_space(), ExecuteSingleRow_returns_the_first_row_and_null_when_there_are_none(), Timeout_is_propagated_to_the_command() (+6 more)

### Community 231 - "Entity (Community 231)"
Cohesion: 0.14
Nodes (14): NpcLootViewModel.cs, catch(), MatchesFilter(), ReloadAsync(), OnRowPropertyChanged(), OnSelectedRowChanged(), Perpetuum.AdminTool.ViewModels, OnFilterTextChanged() (+6 more)

### Community 241 - "Entity (Community 241)"
Cohesion: 0.27
Nodes (14): FieldTerminal.cs, FieldTerminal.cs, UseItem(), OnRemovedFromZone(), SendInfoToCharacter(), Perpetuum.Units.FieldTerminals, ToDictionary(), GetPublicContainer() (+6 more)

### Community 240 - "Entity (Community 240)"
Cohesion: 0.14
Nodes (14): DockingBaseHelper.cs, LoadUnit(), LoadUnitOrThrow(), Perpetuum.Units.DockingBases, GetTrainingDockingBase(), GetMarket(), GetPublicContainer(), GetPublicCorporationHangarStorage() (+6 more)

### Community 239 - "Entity (Community 239)"
Cohesion: 0.14
Nodes (14): RobotTemplateEditorViewModel.cs, TrySerialize(), while(), OnChassisDefinitionChanged(), ModuleData, for(), CategoryFlagsMask(), ToInt() (+6 more)

### Community 235 - "Entity (Community 235)"
Cohesion: 0.14
Nodes (14): SessionManager.cs, using(), Perpetuum.Services.Sessions, Start(), OnSessionRsaKeyReceived(), switch(), Remove(), OnConnectionAccepted() (+6 more)

### Community 226 - "Entity (Community 226)"
Cohesion: 0.14
Nodes (14): GoodiePackHandler.cs, GetNonRedeemedCampaignIds(), GetGoodiePacks(), GetAll(), CreateItems(), GetMyRedeemableItems(), Activate(), Perpetuum.Services.Relay (+6 more)

### Community 216 - "Entity (Community 216)"
Cohesion: 0.27
Nodes (14): Alliance.cs, Alliance.cs, IsMember(), IsCorporationMember(), if(), GetOrThrow(), GetCharacterMembers(), DefaultAlliance (+6 more)

### Community 217 - "Entity (Community 217)"
Cohesion: 0.27
Nodes (14): DefaultCorporation.cs, DefaultCorporation.cs, Perpetuum.Groups.Corporations, if(), IsFreelancerCorporation(), return(), switch(), GetFreelancerCorporation() (+6 more)

### Community 223 - "Entity (Community 223)"
Cohesion: 0.14
Nodes (14): PerpetuumBootstrapper.cs, Start(), Init(), InvalidOperationException(), PerpetuumBootstrapper, Perpetuum.Bootstrapper, WaitForStop(), TerrainFactory() (+6 more)

### Community 222 - "Entity (Community 222)"
Cohesion: 0.27
Nodes (14): MineralScanResultRepository.cs, MineralScanResultRepository.cs, DeleteAll(), CreateFromRecord(), InsertOrThrow(), Factory(), if(), GetAll() (+6 more)

### Community 246 - "Entity (Community 246)"
Cohesion: 0.27
Nodes (14): TerraformingMultiModule.cs, TerraformingMultiModule.cs, ConsumeAmmo(), BlurTerraformingOperation(), OnAction(), GetTerraformingOperation(), CreateBeam(), if() (+6 more)

### Community 245 - "Entity (Community 245)"
Cohesion: 0.27
Nodes (14): WeaponAmmo.cs, WeaponAmmo.cs, WeaponAmmo, UpdateCleanDamages(), Perpetuum.Modules.Weapons, Initialize(), GetPropertyModifier(), ModifyOptimalRange() (+6 more)

### Community 243 - "Entity (Community 243)"
Cohesion: 0.14
Nodes (14): TranslationsView.xaml.cs, OnRemoveSelectedClick(), OnDataContextChanged(), OnLanguagesChanged(), OnReloadClick(), OnAddLanguageClick(), OnAddKeyClick(), InitializeComponent() (+6 more)

### Community 248 - "Entity (Community 248)"
Cohesion: 0.14
Nodes (14): Area.cs, Point(), IntersectsWith(), GetRandomPosition(), Perpetuum, GetPositions(), ToString(), GetOffset() (+6 more)

### Community 233 - "Entity (Community 233)"
Cohesion: 0.27
Nodes (14): FlockEscalationSelector.cs, FlockEscalationSelector.cs, IEscalatingPresenceFlockSelector, GetFlocksForPresenceLevel(), GetMaxLevelForPresence(), IEscalatingFlocksReader, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence (+6 more)

### Community 211 - "Entity (Community 211)"
Cohesion: 0.27
Nodes (14): ZoneEffectHandler.cs, ZoneEffectHandler.cs, RemoveEffect(), OnEnterZone(), OnZoneEffectAdded(), OnZoneEffectRemoved(), Perpetuum.Zones.Effects.ZoneEffects, if() (+6 more)

### Community 213 - "Entity (Community 213)"
Cohesion: 0.14
Nodes (14): Egg.cs, RemoveSummoner(), EndProgressBar(), RemoveFromZone(), OnUpdate(), Perpetuum.Zones.Eggs, Egg(), ClearSummoners() (+6 more)

### Community 218 - "Entity (Community 218)"
Cohesion: 0.27
Nodes (14): GravelLayer.cs, GravelLayer.cs, Insert(), GravelLayer(), if(), GravelRepository(), GravelConfiguration(), for() (+6 more)

### Community 242 - "Entity (Community 242)"
Cohesion: 0.14
Nodes (14): SeasonAdminCommandHandlers.cs, var(), SeasonInfo(), SeasonCreate(), SeasonAddTier(), SeasonForceEnd(), SeasonDeactivate(), SeasonAddObjective() (+6 more)

### Community 234 - "Entity (Community 234)"
Cohesion: 0.27
Nodes (14): ChannelMemberRepository.cs, ChannelMemberRepository.cs, Delete(), ChannelMemberRepository, ChannelMember(), if(), GetAllByCharacter(), Get() (+6 more)

### Community 238 - "Entity (Community 238)"
Cohesion: 0.14
Nodes (14): SeasonRepository.cs, using(), SeasonRepository(), if(), for(), while(), TierDistributionRow(), VALUES() (+6 more)

### Community 237 - "Entity (Community 237)"
Cohesion: 0.27
Nodes (14): GrowingPresence.cs, GrowingPresence.cs, OnPresenceExpired(), OnWaveSpawn(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, CreateAndAddFlock(), ClearFlocks(), IGrowingPresence (+6 more)

### Community 236 - "Entity (Community 236)"
Cohesion: 0.27
Nodes (14): StandingRepository.cs, StandingRepository.cs, StandingRepository, DeleteNeutralStandings(), Delete(), CreateStandingInfoFromRecord(), Perpetuum.Services.Standing, GetStandingForCharacter() (+6 more)

### Community 214 - "Entity (Community 214)"
Cohesion: 0.27
Nodes (14): GangManager.cs, GangManager.cs, SetRole(), OnGangMemberRemoved(), RemoveMember(), PerpetuumException(), Perpetuum.Groups.Gangs, if() (+6 more)

### Community 212 - "Entity (Community 212)"
Cohesion: 0.27
Nodes (14): RelicInfo.cs, RelicInfo.cs, ToDictionary(), GetFaction(), GetPosition(), GetID(), GetLevel(), Perpetuum.Services.Relics (+6 more)

### Community 244 - "Entity (Community 244)"
Cohesion: 0.27
Nodes (14): RelicSpawnInfo.cs, RelicSpawnInfo.cs, GetRelicInfo(), GetAll(), CreateRelicSpawnInfoFromRecord(), GetPosition(), GetRate(), RelicSpawnInfoRepository() (+6 more)

### Community 232 - "Entity (Community 232)"
Cohesion: 0.27
Nodes (14): DynamicPoolPresence.cs, DynamicPoolPresence.cs, foreach(), DynamicPoolPresence(), CreateWaveState(), for(), CreatePortalState(), SpawnFlock() (+6 more)

### Community 219 - "Entity (Community 219)"
Cohesion: 0.14
Nodes (14): MineralNodeGeneratorBase.cs, KeepOutDist(), IsInRangeOfBaseOrTeleports(), IsKeepOutMaterial(), IsValid(), GenerateNoise(), FindStartPosition(), CreateMineralNode() (+6 more)

### Community 229 - "Entity (Community 229)"
Cohesion: 0.14
Nodes (14): StandingHandler.cs, WriteStandingLog(), Remove(), ToDictionary(), TryGetStanding(), StandingInfo(), Perpetuum.Services.Standing, GetReputationFor() (+6 more)

### Community 228 - "Entity (Community 228)"
Cohesion: 0.14
Nodes (14): RobotTemplateRelationsViewModel.cs, ResolveTemplateName(), TryAddNew(), SaveAll(), RobotTemplateRelationsViewModel(), MatchesFilter(), catch(), ResolveEntityName() (+6 more)

### Community 227 - "Entity (Community 227)"
Cohesion: 0.27
Nodes (14): IDecorHandler.cs, IDecorHandler.cs, DeleteDecorSql(), DecorObjectsToDictionary(), DeleteDecor(), UpdateDecorSql(), SpreadDecorDelete(), SetDecor() (+6 more)

### Community 215 - "Entity (Community 215)"
Cohesion: 0.14
Nodes (14): PBSEffectNode.cs, OnEffectRemoved(), Init(), if(), OnEffectChanged(), OnApplyEffect(), EnergyStateFactory(), ActiveEnergyState() (+6 more)

### Community 247 - "Entity (Community 247)"
Cohesion: 0.14
Nodes (14): CoveringAI.cs, Update(), ToAggressorAI(), Point(), ToHomeAI(), SelectScreenFriendly(), IsValidCoverPosition(), FindNewCoverPositionAsync() (+6 more)

### Community 280 - "Entity (Community 280)"
Cohesion: 0.15
Nodes (13): AdminCommandHandlers.cs, if(), CheckRequiredArgLength(), foreach(), HandleLocalRequest(), CheckZoneId(), ChatCommand(), catch() (+5 more)

### Community 279 - "Entity (Community 279)"
Cohesion: 0.29
Nodes (13): RemoteCommandTranslatorModule.cs, RemoteCommandTranslatorModule.cs, AddProperty(), AcceptVisitor(), RemoteCommandTranslatorModule(), SetupEffect(), OnApplyingEffect(), ItemPropertyModifier() (+5 more)

### Community 278 - "Entity (Community 278)"
Cohesion: 0.15
Nodes (13): NewItemDialogViewModel.cs, SeedTranslations(), SaveAsync(), NewItemDialogViewModel(), OnCloneSourceChanged(), InitializeAsync(), nameof(), LoadCloneAsync() (+5 more)

### Community 276 - "Entity (Community 276)"
Cohesion: 0.29
Nodes (13): IRelic.cs, IRelic.cs, Init(), IRelic, GetPosition(), IsAlive(), GetRelicInfo(), SetLoots() (+5 more)

### Community 273 - "Entity (Community 273)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Terrain.cs, ZoneExtensions.Terrain.cs, IsWalkableForNpc(), GetPosition(), if(), IsWalkable(), GetZ(), CreateArea() (+5 more)

### Community 271 - "Entity (Community 271)"
Cohesion: 0.29
Nodes (13): NatDiscoverer.cs, NatDiscoverer.cs, ReleaseAll(), NatDeviceNotFoundException(), if(), NatDiscoverer, Open.Nat, RenewMappings() (+5 more)

### Community 281 - "Entity (Community 281)"
Cohesion: 0.15
Nodes (13): PackagesViewModel.cs, DeletePackage(), LoadAsync(), BuildEnglishNameMap(), LoadSelectedDetailAsync(), NewPackage(), SaveNewPackage(), OnSelectedPackageChanged() (+5 more)

### Community 285 - "Entity (Community 285)"
Cohesion: 0.15
Nodes (13): NpcSpawnEventHandler.cs, HandleMessage(), foreach(), FindSpawnPosition(), CleanupAllAttackers(), GetNextWave(), GetHomePos(), CheckState() (+5 more)

### Community 283 - "Entity (Community 283)"
Cohesion: 0.15
Nodes (13): SmartCreature.cs, SmartCreature(), RecalculateOptimalCombatRange(), RemovePseudoThreat(), return(), LookingForHostiles(), RecalculateMaxCombatRange(), UpdatePseudoThreats() (+5 more)

### Community 269 - "Entity (Community 269)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthRepository.cs, EconomyMarketHealthRepository.cs, LoadPriceIndexAsync(), LoadAgeBucketsAsync(), LoadBasketAsync(), if(), LoadMarketDataAsync(), var() (+5 more)

### Community 254 - "Entity (Community 254)"
Cohesion: 0.15
Nodes (13): SpecimenProcessingSAP.cs, AppendPlayerTopScoresToPacket(), GenerateSpecimenProcessingItemList(), AppendTopScoresToPacket(), SubmitItem(), IsInRangeOf3D(), IncrementPlayerScore(), PlayerItemProgress (+5 more)

### Community 253 - "Entity (Community 253)"
Cohesion: 0.29
Nodes (13): Searcher.cs, Searcher.cs, while(), Receive(), foreach(), RaiseDeviceFound(), Open.Nat.Discovery, if() (+5 more)

### Community 252 - "Entity (Community 252)"
Cohesion: 0.15
Nodes (13): AutoMarketRepository.cs, foreach(), switch(), Perpetuum.AdminTool.AutoMarket, LoadTradeListAsync(), RefreshNowAsync(), LoadPricingTraceAsync(), LoadNicFlowAsync() (+5 more)

### Community 251 - "Entity (Community 251)"
Cohesion: 0.29
Nodes (13): ConnectionActivityTests.cs, ConnectionActivityTests.cs, The_gap_still_in_progress_does_not_count_towards_the_longest(), The_longest_gap_is_the_widest_interval_between_two_receives(), The_longest_gap_survives_shorter_gaps_that_follow_it(), Receiving_data_resets_the_silence(), ConnectionActivityTests, Concurrent_receives_do_not_lose_the_longest_gap() (+5 more)

### Community 263 - "Entity (Community 263)"
Cohesion: 0.29
Nodes (13): MineralNodeRepository.cs, MineralNodeRepository.cs, using(), Perpetuum.Zones.Terrains.Materials.Minerals, MineralNodeRepository(), Update(), NullMineralNodeRepository, GetAll() (+5 more)

### Community 262 - "Entity (Community 262)"
Cohesion: 0.29
Nodes (13): GeoScannerModule.cs, GeoScannerModule.cs, Perpetuum.Zones.Scanning.Modules, switch(), OnAction(), UpdateProperty(), MiningProbeAccuracy(), ConsumeAmmo() (+5 more)

### Community 258 - "Entity (Community 258)"
Cohesion: 0.29
Nodes (13): CalibrationProgram.cs, CalibrationProgram.cs, ToString(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, OnInsertToDb(), SetTargetFromConfig(), ToDictionary(), CalibrationProgram() (+5 more)

### Community 257 - "Entity (Community 257)"
Cohesion: 0.29
Nodes (13): DisplayMissionSpotsProcess.cs, DisplayMissionSpotsProcess.cs, foreach(), DisplayMissionSpotsProcess(), CollectMissionSpots(), Factory(), DoBeams(), Update() (+5 more)

### Community 277 - "Entity (Community 277)"
Cohesion: 0.29
Nodes (13): AllianceHelper.cs, AllianceHelper.cs, GetAllianceEidByFractionString(), AllianceNameOrNickTaken(), AllianceRoleHistory(), foreach(), return(), IsAnyRole() (+5 more)

### Community 259 - "Entity (Community 259)"
Cohesion: 0.29
Nodes (13): ActiveLayer.cs, ActiveLayer.cs, Update(), ProcessLayerActions(), RunAction(), Stop(), Start(), lock() (+5 more)

### Community 261 - "Entity (Community 261)"
Cohesion: 0.15
Nodes (13): DecorHandler.cs, SampleDecorEnvironment(), InsertDecorSql(), Initialize(), Perpetuum.Zones.Decors, foreach(), SpreadDecorDelete(), UpdateDecorSql() (+5 more)

### Community 264 - "Entity (Community 264)"
Cohesion: 0.29
Nodes (13): OverheatHandler.cs, OverheatHandler.cs, RemoveAllOverheatEffects(), Perpetuum.Robots, OverheatHandler(), ProcessOverheat(), lock(), ItemPropertyModifier() (+5 more)

### Community 265 - "Entity (Community 265)"
Cohesion: 0.15
Nodes (13): EntityRepository.cs, Perpetuum.EntityFramework, LoadRawTree(), LoadByOwner(), LoadTree(), Insert(), GetFirstLevelChildrenByOwner(), GetChildrenCount() (+5 more)

### Community 266 - "Entity (Community 266)"
Cohesion: 0.29
Nodes (13): ZoneContainerRequestHandler.cs, ZoneContainerRequestHandler.cs, if(), CheckPvpState(), CheckFieldTerminalRange(), HandleRequest(), GetFieldTerminal(), CheckCombatState() (+5 more)

### Community 275 - "Entity (Community 275)"
Cohesion: 0.15
Nodes (13): Area.cs, Union(), Slice(), Intersect(), SqrDistance(), if(), Area(), for() (+5 more)

### Community 284 - "Entity (Community 284)"
Cohesion: 0.15
Nodes (13): PresencesViewModel.cs, OnFilterTextChanged(), catch(), MatchesFilter(), RemoveSelected(), Perpetuum.AdminTool.ViewModels, PresencesViewModel(), ReloadAsync() (+5 more)

### Community 288 - "Entity (Community 288)"
Cohesion: 0.15
Nodes (13): DefaultCorporationDataCache.cs, Perpetuum.Groups.Corporations, LoadAll(), IsAllianceDefault(), LoadCorporationInfo(), LoadAllianceRaces(), GetPureCorporationFromAllianceByPostFix(), GetByAlliance() (+5 more)

### Community 272 - "Entity (Community 272)"
Cohesion: 0.29
Nodes (13): TerrainUpdateNotifier.cs, TerrainUpdateNotifier.cs, UpdateHolderCell(), UpdateGrid(), EnqueueNewUpdates(), DequeueNewUpdates(), Update(), if() (+5 more)

### Community 260 - "Entity (Community 260)"
Cohesion: 0.29
Nodes (13): HostShutDownManager.cs, HostShutDownManager.cs, CreateShutdownTask(), CancelShutdown(), Shutdown(), if(), Perpetuum.Host, SendToAll() (+5 more)

### Community 256 - "Entity (Community 256)"
Cohesion: 0.29
Nodes (13): CategoryFlagsExtensions.cs, CategoryFlagsExtensions.cs, Perpetuum, return(), while(), IsUniqueCategoryFlags(), IsCategory(), GetCategoryFlagsTree() (+5 more)

### Community 249 - "Entity (Community 249)"
Cohesion: 0.29
Nodes (13): MissionInProgressCollector.cs, MissionInProgressCollector.cs, AddMissionInProgress(), Reset(), Perpetuum.Services.MissionEngine.AdministratorObjects, RemoveMissionInProgress(), AnyMissionOfCategotryAndLevelRunning(), AnyMissionOfCategotryRunning() (+5 more)

### Community 250 - "Entity (Community 250)"
Cohesion: 0.15
Nodes (13): Position.cs, IsWithinRangeOf2D(), GetRandomPositionInRange2D(), if(), GetUlongHashCode(), IsInRangeOf2D(), Position(), Point() (+5 more)

### Community 282 - "Entity (Community 282)"
Cohesion: 0.29
Nodes (13): FakeDbCommand.cs, FakeDbCommand.cs, CreateParameter(), Cancel(), ExecuteNonQuery(), Contains(), Dispose(), RemoveAt() (+5 more)

### Community 270 - "Entity (Community 270)"
Cohesion: 0.15
Nodes (13): TcpConnection.cs, OnProcessOutputPacketData(), Dispose(), OnDisconnected(), fixed(), IsConnected(), StartSending(), ReceiveCallback() (+5 more)

### Community 274 - "Entity (Community 274)"
Cohesion: 0.15
Nodes (13): ZoneExtensions.cs, IsValidPosition(), FindPassablePointInRadius(), FindWalkableArea(), ILayerFileIO, IsTerrainConditionsMatchInRange(), UpdateCorporation(), using() (+5 more)

### Community 268 - "Entity (Community 268)"
Cohesion: 0.29
Nodes (13): Observable.cs, Observable.cs, OnError(), if(), foreach(), OnCompleted(), Observable, Create() (+5 more)

### Community 267 - "Entity (Community 267)"
Cohesion: 0.29
Nodes (13): TrainingExitStrategy.cs, TrainingExitStrategy.cs, CharacterWizardInfo(), switch(), TrainingExitStrategy(), if(), Factory(), HardcodedLookUp() (+5 more)

### Community 255 - "Entity (Community 255)"
Cohesion: 0.29
Nodes (13): MassMailer.cs, MassMailer.cs, OpenMail(), ListFolder(), if(), foreach(), NewMassMailCount(), WriteMailToTargets() (+5 more)

### Community 286 - "Entity (Community 286)"
Cohesion: 0.29
Nodes (13): ZoneExtensions.Beam.cs, ZoneExtensions.Beam.cs, CreateSingleBeamToPositions(), CreateBeam(), CreateBeams(), CreateDebugBeam(), CreateAlignedDebugBeam(), Perpetuum.Zones (+5 more)

### Community 287 - "Entity (Community 287)"
Cohesion: 0.15
Nodes (13): ProductionDescription.cs, ProcessComponentRequirement(), GetRequiredComponentsInfo(), GetPrototypeDefinition(), Perpetuum.Services.ProductionEngine, Factory(), CreateRefineResult(), ToDictionary() (+5 more)

### Community 289 - "Entity (Community 289)"
Cohesion: 0.29
Nodes (13): EconomyMarketHealthViewModel.cs, EconomyMarketHealthViewModel.cs, foreach(), CanRefresh(), EconomyMarketHealthViewModel(), catch(), AddBasketItem(), RemoveBasketItem() (+5 more)

### Community 345 - "Entity (Community 345)"
Cohesion: 0.17
Nodes (12): Damage.cs, WithDamages(), Perpetuum.Modules.Weapons, WithAllDamageTypes(), foreach(), IDamageBuilder, DamageInfo(), Damage() (+4 more)

### Community 344 - "Entity (Community 344)"
Cohesion: 0.32
Nodes (12): ServerStateInfo.cs, ServerStateInfo.cs, ServerInfoManager(), ServerInfo, PostCurrentServerInfoToWebService(), IServerInfoManager, Perpetuum.Services.Relay, SaveServerInfoToDb() (+4 more)

### Community 343 - "Entity (Community 343)"
Cohesion: 0.17
Nodes (12): NormalRoamingPathFinder.cs, while(), CalculateCost(), Distance(), CompareTo(), Perpetuum.Zones.NpcSystem.Presences.PathFinders, GetHashCode(), FindSpawnPosition() (+4 more)

### Community 342 - "Entity (Community 342)"
Cohesion: 0.17
Nodes (12): CustomRiftConfig.cs, GetExclusionCategories(), GetDestinations(), foreach(), GetDestination(), TrySpawnRift(), IN(), ToString() (+4 more)

### Community 341 - "Entity (Community 341)"
Cohesion: 0.17
Nodes (12): PBSConnection.cs, Equals(), DebugDictionary(), DeleteFromDb(), UpdateWeightToSql(), return(), ToString(), Perpetuum.Zones.PBS.Connections (+4 more)

### Community 340 - "Entity (Community 340)"
Cohesion: 0.36
Nodes (12): UnstackAmount.cs, UnstackAmount.cs, UnstackAmount.cs, using(), if(), HandleRequest(), UnstackAmount, Perpetuum.RequestHandlers (+4 more)

### Community 339 - "Entity (Community 339)"
Cohesion: 0.32
Nodes (12): InsurancePriceRefreshService.cs, InsurancePriceRefreshService.cs, Stop(), Perpetuum.Services.Insurance, Refresh(), Start(), RefreshAsync(), catch() (+4 more)

### Community 338 - "Entity (Community 338)"
Cohesion: 0.32
Nodes (12): PassiveEffectModule.cs, PassiveEffectModule.cs, Update(), SetupEffect(), OnApplyingEffect(), SetRenewRequired(), RemoveEffect(), Perpetuum.Modules.EffectModules (+4 more)

### Community 332 - "Entity (Community 332)"
Cohesion: 0.32
Nodes (12): CorporateHangarFolder.cs, CorporateHangarFolder.cs, CreateCorporateHangarFolder(), AddItem(), CorporateHangarFolder, AcceptVisitor(), SetLogging(), OnLoadFromDb() (+4 more)

### Community 331 - "Entity (Community 331)"
Cohesion: 0.17
Nodes (12): CombatDrone.cs, UpdateVisibility(), OnUpdate(), UpdateUnitVisibility(), Perpetuum.Zones.RemoteControl, OnUnitLockStateChanged(), IsHostilePlayer(), AcceptVisitor() (+4 more)

### Community 333 - "Entity (Community 333)"
Cohesion: 0.17
Nodes (12): MailHandler.cs, MoveToFolder(), OpenMail(), SendWelcomeMailBeginTutorial(), NewMailCount(), Perpetuum.Services.Mail, using(), DeleteFolder() (+4 more)

### Community 334 - "Entity (Community 334)"
Cohesion: 0.17
Nodes (12): Presence.cs, CreateFlock(), AddDebugInfoToDictionary(), ClearFlocks(), Update(), ToString(), OnFlockNpcCreated(), ToDictionary() (+4 more)

### Community 335 - "Entity (Community 335)"
Cohesion: 0.17
Nodes (12): ProximityDevice.cs, GetRegisteredCharacters(), GetMaxRegisteredCount(), GetProbeInfo(), SetDespawnTime(), OnDeviceDead(), SendDeviceCreated(), OnUnitsFound() (+4 more)

### Community 336 - "Entity (Community 336)"
Cohesion: 0.17
Nodes (12): DataRecordExtensions.cs, GetStepper(), Contains(), default(), DataRecordStepper(), valueFactory(), Perpetuum.Data, ToInsertString() (+4 more)

### Community 337 - "Entity (Community 337)"
Cohesion: 0.32
Nodes (12): SapAttackers.cs, SapAttackers.cs, for(), GetActivePresence(), HasActivePresence(), Perpetuum.Zones.NpcSystem.SapAttackers, NotImplementedException(), if() (+4 more)

### Community 347 - "Entity (Community 347)"
Cohesion: 0.32
Nodes (12): SelectionValidator.cs, SelectionValidator.cs, TwoPointIslandValidator(), IsTargetSelectionValid(), TargetSelectionValidator(), Perpetuum.Services.MissionEngine.MissionDataCacheObjects, LoadAllValidators(), ITargetSelectionValidator (+4 more)

### Community 349 - "Entity (Community 349)"
Cohesion: 0.17
Nodes (12): DrawMissionTargetLog.cs, DrawOneCategory(), ArgumentOutOfRangeException(), DrawMissionTargetLog(), DrawEllipseOnPoint(), switch(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing, MissionTargetSuccessLogEntry (+4 more)

### Community 348 - "Entity (Community 348)"
Cohesion: 0.17
Nodes (12): Unit.Visibility.cs, UpdateVisibilityOf(), UpdatePlayerVisibility(), IsDetected(), IsInRangeOf3D(), IsVisible(), Perpetuum.Units, GetVisibleUnits() (+4 more)

### Community 329 - "Entity (Community 329)"
Cohesion: 0.32
Nodes (12): MissionObjects.cs, MissionObjects.cs, Perpetuum.Services.MissionEngine.Missions, MissionStandingChange(), MissionProgressUpdate, MissionReward(), MissionStandingRequirement(), ToString() (+4 more)

### Community 310 - "Entity (Community 310)"
Cohesion: 0.32
Nodes (12): EquipmentSetChanges.cs, EquipmentSetChanges.cs, RawSqlChange(), BuildRenameSet(), BuildInsertSet(), Perpetuum.AdminTool.EquipmentSets, BuildUpsertThreshold(), BuildInsertMember() (+4 more)

### Community 309 - "Entity (Community 309)"
Cohesion: 0.17
Nodes (12): ProductionInProgress.cs, ResumeProduction(), ProductionInProgress(), ProductionInProgressRepository(), PauseProduction(), if(), GetAllByFacility(), GetAll() (+4 more)

### Community 308 - "Entity (Community 308)"
Cohesion: 0.32
Nodes (12): Ammo.cs, Ammo.cs, if(), ModifyFalloff(), ModifyOptimalRange(), ModifyCycleTime(), GetParentRobot(), Ammo (+4 more)

### Community 307 - "Entity (Community 307)"
Cohesion: 0.32
Nodes (12): IGangManager.cs, IGangManager.cs, IGangManager, GetGang(), JoinMember(), Perpetuum.Groups.Gangs, GetGangByMember(), DisbandGang() (+4 more)

### Community 306 - "Entity (Community 306)"
Cohesion: 0.17
Nodes (12): PerpetuumBootstrapper.cs, TypedParameter(), Stop(), InitRelayManager(), InitGame(), Map(), ReleaseAllUpnp(), return() (+4 more)

### Community 305 - "Entity (Community 305)"
Cohesion: 0.17
Nodes (12): PBSEgg.cs, Perpetuum.Zones.PBS, OnRemovedFromZone(), OnEnterZone(), OnSummonSuccess(), OnDead(), Initialize(), catch() (+4 more)

### Community 304 - "Entity (Community 304)"
Cohesion: 0.32
Nodes (12): PresencesView.xaml.cs, PresencesView.xaml.cs, while(), if(), InitializeComponent(), OnAddClick(), Perpetuum.AdminTool.Views, OnRemoveClick() (+4 more)

### Community 296 - "Entity (Community 296)"
Cohesion: 0.17
Nodes (12): ZoneEnterQueueService.cs, Factory(), catch(), EnqueuePlayer(), QueueItem, ProcessQueue(), ProcessQueueAsync(), Perpetuum.Zones (+4 more)

### Community 295 - "Entity (Community 295)"
Cohesion: 0.32
Nodes (12): MineralConfiguration.cs, MineralConfiguration.cs, ToString(), foreach(), if(), ReadAll(), IMineralConfigurationReader, MineralConfiguration (+4 more)

### Community 298 - "Entity (Community 298)"
Cohesion: 0.17
Nodes (12): BeamBuilder.cs, WithType(), WithSlot(), WithSource(), WithTarget(), WithState(), Build(), IBeamBuilder (+4 more)

### Community 299 - "Entity (Community 299)"
Cohesion: 0.32
Nodes (12): Unit.States.cs, Unit.States.cs, AppendToPacket(), HasFlag(), UnitStates(), Unit, Perpetuum.Units, SetFlag() (+4 more)

### Community 300 - "Entity (Community 300)"
Cohesion: 0.17
Nodes (12): PBSFacilityUpgradeNode.cs, AcceptVisitor(), CreateActiveEnergyState(), CreateWarmUpEnergyState(), ToDictionary(), Perpetuum.Zones.PBS.ProductionNodes, IsContributing(), GetLevelIncrease() (+4 more)

### Community 301 - "Entity (Community 301)"
Cohesion: 0.32
Nodes (12): PBSTerritorialVisibilityHelper.cs, PBSTerritorialVisibilityHelper.cs, if(), AddToDictionary(), DockingBaseMapVisibility(), SetDockingBaseVisibleOnMap(), Perpetuum.Zones.PBS, Init() (+4 more)

### Community 311 - "Entity (Community 311)"
Cohesion: 0.32
Nodes (12): IndustrialValueManager.cs, IndustrialValueManager.cs, IndustrialValueManager, foreach(), GetMostValuableTarget(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, if(), ToDebugString() (+4 more)

### Community 312 - "Entity (Community 312)"
Cohesion: 0.32
Nodes (12): NullZoneSession.cs, NullZoneSession.cs, EnqueueLayerUpdates(), CancelLogout(), SendPacket(), SendBeam(), Perpetuum.Zones, SendBeamIfVisible() (+4 more)

### Community 317 - "Entity (Community 317)"
Cohesion: 0.32
Nodes (12): StackFSM.cs, StackFSM.cs, DirectClear(), Clear(), Update(), Push(), Pop(), Perpetuum.StateMachines (+4 more)

### Community 316 - "Entity (Community 316)"
Cohesion: 0.32
Nodes (12): UnequipAmmo.cs, UnequipAmmo.cs, using(), CheckCombatState(), CheckActiveModules(), Perpetuum.RequestHandlers.Zone.Containers, CheckPvpState(), if() (+4 more)

### Community 328 - "Entity (Community 328)"
Cohesion: 0.32
Nodes (12): EconomySnapshotService.cs, EconomySnapshotService.cs, Init(), catch(), if(), EconomySnapshotService, Start(), TakeSnapshot() (+4 more)

### Community 327 - "Entity (Community 327)"
Cohesion: 0.17
Nodes (12): NatDevice.cs, UnregisterMapping(), GetExternalIPAsync(), GetAllMappingsAsync(), for(), ReleaseSessionMappings(), Open.Nat, RegisterMapping() (+4 more)

### Community 326 - "Entity (Community 326)"
Cohesion: 0.32
Nodes (12): PublicCorporationHangarStorage.cs, PublicCorporationHangarStorage.cs, AddItem(), AcceptVisitor(), ToDictionary(), GetCorporationHangarRentInfo(), GetParentDockingBase(), if() (+4 more)

### Community 325 - "Entity (Community 325)"
Cohesion: 0.32
Nodes (12): Refinery.cs, Refinery.cs, return(), GetFacilityInfo(), GetAdditiveComponent(), Refinery, Perpetuum.Services.ProductionEngine.Facilities, Refine() (+4 more)

### Community 324 - "Entity (Community 324)"
Cohesion: 0.17
Nodes (12): PointExtensions.cs, while(), IsInRange(), GetNonDiagonalNeighbours(), OffsetInDirection(), Perpetuum, return(), GetNearestPoint() (+4 more)

### Community 322 - "Entity (Community 322)"
Cohesion: 0.36
Nodes (12): RelocateItems.cs, RelocateItems.cs, RelocateItems.cs, RelocateItems, HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Zone.Containers (+4 more)

### Community 321 - "Entity (Community 321)"
Cohesion: 0.32
Nodes (12): IEntityDefaultReader.cs, IEntityDefaultReader.cs, TryGet(), GetAll(), Get(), Exists(), Perpetuum.EntityFramework, GetByEid() (+4 more)

### Community 320 - "Entity (Community 320)"
Cohesion: 0.17
Nodes (12): AlarmSwitch.cs, OnUpdate(), GetUseResult(), Perpetuum.Services.MissionEngine.MissionStructures, Update(), IsInAlarmSwitchRange(), catch(), CreateInteractionBeam() (+4 more)

### Community 314 - "Entity (Community 314)"
Cohesion: 0.17
Nodes (12): ItemProperty.cs, foreach(), AppendToPacket(), AddToDictionary(), Perpetuum.Items, ToPropertyModifier(), ItemProperty(), ToDictionary() (+4 more)

### Community 313 - "Entity (Community 313)"
Cohesion: 0.32
Nodes (12): Corporation.Helpers.cs, Corporation.Helpers.cs, Corporation, Get(), Create(), values(), Perpetuum.Groups.Corporations, GetOrThrow() (+4 more)

### Community 315 - "Entity (Community 315)"
Cohesion: 0.32
Nodes (12): Grid.cs, Grid.cs, Perpetuum.Collections.Spatial, GetCell(), Grid(), if(), GetCells(), GetCellCoordIndex() (+4 more)

### Community 318 - "Entity (Community 318)"
Cohesion: 0.17
Nodes (12): TerraformHandler.cs, Point(), Factory(), Perpetuum.Zones.Terrains.Terraforming, FeedbackTypeSelector, Update(), VisitBlurTerraformingOperation(), using() (+4 more)

### Community 319 - "Entity (Community 319)"
Cohesion: 0.32
Nodes (12): GetEntityDefaults.cs, GetEntityDefaults.cs, Build(), AddEntityInfo(), AddItemInfo(), InfoBuilder(), GetEntityDefaults(), HandleRequest() (+4 more)

### Community 294 - "Entity (Community 294)"
Cohesion: 0.32
Nodes (12): MissionAgent.cs, MissionAgent.cs, foreach(), FromRecord(), CollectMyMissions(), Perpetuum.Services.MissionEngine.Missions, GetConfigMissionsByCategoryAndLevel(), MissionAgent() (+4 more)

### Community 290 - "Entity (Community 290)"
Cohesion: 0.32
Nodes (12): IZoneSession.cs, IZoneSession.cs, SendTerrainData(), SendBeam(), Perpetuum.Zones, SendBeamIfVisible(), SendPacket(), ResetLogoutTimer() (+4 more)

### Community 292 - "Entity (Community 292)"
Cohesion: 0.17
Nodes (12): WallHealerDeployer.cs, GetWallHealerRadius(), CreateDeployableItem(), GetWallHealerCycleTime(), WallHealer, Initialize(), IsMedicineLeft(), OnUpdate() (+4 more)

### Community 291 - "Entity (Community 291)"
Cohesion: 0.17
Nodes (12): ZoneExtensions.Unit.cs, UpdateUnitRelations(), GetUnitOrThrow(), GetBuildingsDictionaryForCharacter(), GetTeleportColumns(), GetStaticUnits(), IsUnitWithCategoryInRange(), GetUnitsWithinRange2D() (+4 more)

### Community 293 - "Entity (Community 293)"
Cohesion: 0.32
Nodes (12): RobotTemplateRelationsExtensions.cs, RobotTemplateRelationsExtensions.cs, FilterByRaceID(), FilterByMissionLevel(), if(), GetRandomIndustrialNpc(), GetRelatedTemplate(), GetStarterMaster() (+4 more)

### Community 323 - "Entity (Community 323)"
Cohesion: 0.36
Nodes (12): ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo.cs, ChangeAmmo, using(), if(), HandleRequest(), CheckPvpState() (+4 more)

### Community 302 - "Entity (Community 302)"
Cohesion: 0.17
Nodes (12): GrowthStates.cs, RunTask(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, SetSpawnDelay(), NextWaveReady(), SpawnNextWave(), Update(), IsLocalRadiusClearForBase() (+4 more)

### Community 303 - "Entity (Community 303)"
Cohesion: 0.32
Nodes (12): EconomyMoneySupplyRepository.cs, EconomyMoneySupplyRepository.cs, while(), LoadTop10Async(), LoadTotalNicAsync(), Perpetuum.AdminTool.Economy, LoadTop10CorpAsync(), EconomyMoneySupplyRepository() (+4 more)

### Community 346 - "Entity (Community 346)"
Cohesion: 0.32
Nodes (12): IMessageSender.cs, IMessageSender.cs, IMessageSender, ICorporationMessageSender, SendToOnlineCharacters(), SendToAccount(), SendToCharacters(), SendByCorporationRole() (+4 more)

### Community 330 - "Entity (Community 330)"
Cohesion: 0.17
Nodes (12): ExtensionReaderExtensions.cs, Perpetuum.Services.ExtensionService, GetExtensionsByAggregateField(), GetRequiredExtensions(), GetPrerequiredExtensionsOf(), GetExtensionPrerequireTree(), GetExtensionIDByName(), Extension() (+4 more)

### Community 297 - "Entity (Community 297)"
Cohesion: 0.32
Nodes (12): ClientConnection.cs, ClientConnection.cs, SendHandshake(), Perpetuum.Network, Send(), SendAsync(), OnReceived(), if() (+4 more)

### Community 356 - "Entity (Community 356)"
Cohesion: 0.35
Nodes (11): ProcessExtensions.cs, ProcessExtensions.cs, ToCompositeProcess(), if(), Perpetuum.Threading.Process, ToAsync(), TimedProcess(), AsyncProcess() (+3 more)

### Community 364 - "Entity (Community 364)"
Cohesion: 0.35
Nodes (11): AnonymousProcess.cs, AnonymousProcess.cs, AnonymousProcess(), Perpetuum.Threading.Process, CompositeProcess(), AddProcess(), foreach(), _updater() (+3 more)

### Community 362 - "Entity (Community 362)"
Cohesion: 0.18
Nodes (11): FreeRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, TryGetMinSlope(), ToString(), GetHashCode(), TryGetMaxHomeRange(), foreach(), FindSpawnPosition() (+3 more)

### Community 360 - "Entity (Community 360)"
Cohesion: 0.18
Nodes (11): ZoneMissionTarget.cs, ZoneMissionTarget(), ToString(), DropLootFromSecondaryDefinitionToZone(), AttachToUnit(), ToDictionary(), HandleMissionEvent(), if() (+3 more)

### Community 361 - "Entity (Community 361)"
Cohesion: 0.35
Nodes (11): BlobHandler.cs, BlobHandler.cs, ApplyBlobPenalty(), BlobEffectProperty(), UpdateBlobLevel(), if(), UpdateBlob(), Update() (+3 more)

### Community 359 - "Entity (Community 359)"
Cohesion: 0.18
Nodes (11): GenxyConverter.cs, switch(), SerializeObject(), if(), ConvertIntArray(), ConvertLong(), converter(), ConvertFloat() (+3 more)

### Community 357 - "Entity (Community 357)"
Cohesion: 0.18
Nodes (11): Module.cs, UpdateProperty(), ToDictionary(), Unequip(), SimulateRobotPropertyModifiers(), Perpetuum.Modules, GetPropertyModifiers(), AcceptVisitor() (+3 more)

### Community 413 - "Entity (Community 413)"
Cohesion: 0.18
Nodes (11): RobotTemplate.cs, BuildComponents(), CreateFromDictionary(), ItemScoreSum(), ToDictionary(), OnBuild(), OnValidate(), Perpetuum.Items.Templates (+3 more)

### Community 412 - "Entity (Community 412)"
Cohesion: 0.35
Nodes (11): ThreatManager.cs, ThreatManager.cs, ToDebugString(), ThreatManager, Remove(), foreach(), if(), Perpetuum.Zones.NpcSystem.ThreatManaging (+3 more)

### Community 355 - "Entity (Community 355)"
Cohesion: 0.35
Nodes (11): Extension.cs, Extension.cs, ToString(), return(), GetHashCode(), ToDictionary(), if(), Perpetuum (+3 more)

### Community 414 - "Entity (Community 414)"
Cohesion: 0.18
Nodes (11): UpnpSearcher.cs, Open.Nat.Upnp, CreateUdpClients(), lock(), IsValidClient(), IsValidControllerService(), for(), switch() (+3 more)

### Community 354 - "Entity (Community 354)"
Cohesion: 0.18
Nodes (11): AccountRepository.cs, PerpetuumException(), GetBySteamId(), Insert(), GetAll(), Perpetuum.Accounting, Delete(), AccountRepository (+3 more)

### Community 353 - "Entity (Community 353)"
Cohesion: 0.35
Nodes (11): TierInfo.cs, TierInfo.cs, TierInfo(), ToDictionary(), ToString(), return(), GetHashCode(), if() (+3 more)

### Community 411 - "Entity (Community 411)"
Cohesion: 0.18
Nodes (11): FleeAI.cs, ToHomeAI(), ToAggressorAI(), WriteLog(), ShouldStopFleeing(), Update(), Perpetuum.Zones.NpcSystem.AI, Enter() (+3 more)

### Community 352 - "Entity (Community 352)"
Cohesion: 0.35
Nodes (11): IntrusionHelper.cs, IntrusionHelper.cs, catch(), DoSiegeCorporationSharePayOutAsync(), DoSiegeCorporationSharePayOut(), AddOwnerIncome(), using(), GetMySitesLog() (+3 more)

### Community 351 - "Entity (Community 351)"
Cohesion: 0.18
Nodes (11): SAP.cs, BroadcastSAPInfoPacket(), AppendTopScoresToPacket(), ExtendTimerOnce(), foreach(), using(), SAPPlayerInfo(), OnTakeOver() (+3 more)

### Community 365 - "Entity (Community 365)"
Cohesion: 0.35
Nodes (11): ContainerScannerModule.cs, ContainerScannerModule.cs, Perpetuum.Zones.Scanning.Modules, foreach(), OnTargetScanned(), ContainerScanner(), if(), ContainerScannerModule (+3 more)

### Community 376 - "Entity (Community 376)"
Cohesion: 0.35
Nodes (11): WorstMissionSpots.cs, WorstMissionSpots.cs, GetColorBySpotType(), ArgumentOutOfRangeException(), foreach(), DrawWorstSpotsMap(), DrawEllipseOnPoint(), Perpetuum.RequestHandlers.Zone.StatsMapDrawing (+3 more)

### Community 367 - "Entity (Community 367)"
Cohesion: 0.35
Nodes (11): ZoneRiftConfigs.cs, ZoneRiftConfigs.cs, GetMaxRifts(), GetZoneConfig(), GetMaxLevel(), ZoneRiftConfig(), Perpetuum.Services.RiftSystem, ZoneRiftConfigRepository() (+3 more)

### Community 366 - "Entity (Community 366)"
Cohesion: 0.35
Nodes (11): CharacterExtensionCollection.cs, CharacterExtensionCollection.cs, CharacterExtensionCollection(), SelectById(), GetEnumerator(), GetAll(), GetLevel(), if() (+3 more)

### Community 410 - "Entity (Community 410)"
Cohesion: 0.35
Nodes (11): ProductionPanelViewModel.cs, ProductionPanelViewModel.cs, RemoveComponent(), HasDuplicateIngredients(), if(), Initialize(), Perpetuum.AdminTool.NewItem, LoadFromClone() (+3 more)

### Community 409 - "Entity (Community 409)"
Cohesion: 0.35
Nodes (11): HunterDrone.cs, HunterDrone.cs, UpdateUnitVisibility(), IsQualifyingTarget(), Perpetuum.Zones.RemoteControl, UpdateVisibility(), GetVisibleUnits(), IsDetected() (+3 more)

### Community 386 - "Entity (Community 386)"
Cohesion: 0.18
Nodes (11): EffectHandler.cs, ContainsEffect(), ContainsToken(), EffectHandler(), Remove(), Update(), RemoveEffects(), if() (+3 more)

### Community 385 - "Entity (Community 385)"
Cohesion: 0.35
Nodes (11): IStandingHandler.cs, IStandingHandler.cs, WriteStandingLog(), GetReputationFor(), TryGetStanding(), IStandingHandler, SetStanding(), ReloadStandingForCharacter() (+3 more)

### Community 370 - "Entity (Community 370)"
Cohesion: 0.35
Nodes (11): ConnectionSettingsWindow.xaml.cs, ConnectionSettingsWindow.xaml.cs, OnCancelClick(), ConnectionSettingsWindow(), catch(), if(), InitializeComponent(), Perpetuum.AdminTool.Views (+3 more)

### Community 378 - "Entity (Community 378)"
Cohesion: 0.35
Nodes (11): EntityChanges.cs, EntityChanges.cs, AddIfChanged(), if(), BuildStatChanges(), ComputeChanges(), ComputeDeleteChanges(), foreach() (+3 more)

### Community 377 - "Entity (Community 377)"
Cohesion: 0.35
Nodes (11): IStandingRepository.cs, IStandingRepository.cs, IStandingRepository, InsertStandingLog(), Perpetuum.Services.Standing, InsertOrUpdate(), GetAll(), GetStandingLogs() (+3 more)

### Community 395 - "Entity (Community 395)"
Cohesion: 0.35
Nodes (11): LootGenerator.cs, LootGenerator.cs, if(), for(), Generate(), foreach(), GetInfos(), GetGenerators() (+3 more)

### Community 401 - "Entity (Community 401)"
Cohesion: 0.18
Nodes (11): PlantSeedDeployer.cs, Perpetuum.Zones.PlantTools, Deploy(), foreach(), CountNonDiagonalPlants(), GetTargetPlantType(), using(), while() (+3 more)

### Community 408 - "Entity (Community 408)"
Cohesion: 0.18
Nodes (11): PBSArmorRepairerNode.cs, CreateWarmUpEnergyState(), CreateActiveEnergyState(), ToDictionary(), OnUpdate(), Perpetuum.Zones.PBS.ArmorRepairers, GetDebugInfo(), OnEnterZone() (+3 more)

### Community 407 - "Entity (Community 407)"
Cohesion: 0.18
Nodes (11): ItemPropertyModifier.cs, ToDictionary(), ToString(), ResetToDefaultValue(), Perpetuum.Items, AppendToPacket(), NormalizeExtensionBonus(), ArgumentOutOfRangeException() (+3 more)

### Community 393 - "Entity (Community 393)"
Cohesion: 0.35
Nodes (11): BeamService.cs, BeamService.cs, Remove(), Perpetuum.Zones.Beams, Subscribe(), OnSubscribe(), foreach(), Clear() (+3 more)

### Community 398 - "Entity (Community 398)"
Cohesion: 0.18
Nodes (11): PBSHighwayHandler.cs, GetLiveHighwaySegments(), BoundingArea(), Factory(), Update(), Start(), Perpetuum.Zones.PBS, SubmitMore() (+3 more)

### Community 397 - "Entity (Community 397)"
Cohesion: 0.35
Nodes (11): EconomySinkRepository.cs, EconomySinkRepository.cs, Perpetuum.AdminTool.Economy, LoadInsuranceCoverageAsync(), LoadRawmatLast30Async(), LoadNicOutLast30Async(), LoadAsync(), LoadActivePlayerCountAsync() (+3 more)

### Community 392 - "Entity (Community 392)"
Cohesion: 0.35
Nodes (11): PmpSearcher.cs, PmpSearcher.cs, PmpNatDevice(), IsSearchAddress(), if(), Open.Nat.Pmp, foreach(), Discover() (+3 more)

### Community 391 - "Entity (Community 391)"
Cohesion: 0.35
Nodes (11): GatheringIndustrialDroneAI.cs, GatheringIndustrialDroneAI.cs, Update(), ToAggressorAI(), ReturnToHomePosition(), ToRetreatIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, GatheringIndustrialDroneAI() (+3 more)

### Community 403 - "Entity (Community 403)"
Cohesion: 0.35
Nodes (11): PlantHarvester.cs, PlantHarvester.cs, Factory(), PlantHarvester(), if(), Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, PerpetuumException(), HarvestPlant() (+3 more)

### Community 402 - "Entity (Community 402)"
Cohesion: 0.35
Nodes (11): PackageChanges.cs, PackageChanges.cs, RawSqlChange(), Perpetuum.AdminTool.Packages, BuildUpdatePackage(), BuildInsertPackageItem(), BuildInsertPackage(), BuildInsertPackageWithItems() (+3 more)

### Community 389 - "Entity (Community 389)"
Cohesion: 0.35
Nodes (11): TeleportColumn.cs, TeleportColumn.cs, OnEnterZone(), GetTeleportDescriptions(), GetSourceList(), if(), AcceptVisitor(), ToDictionary() (+3 more)

### Community 374 - "Entity (Community 374)"
Cohesion: 0.35
Nodes (11): IProcessManager.cs, IProcessManager.cs, foreach(), AddProcess(), Stop(), RemoveFirstProcess(), Start(), RemoveProcess() (+3 more)

### Community 373 - "Entity (Community 373)"
Cohesion: 0.35
Nodes (11): FlocksView.xaml.cs, FlocksView.xaml.cs, while(), if(), FlocksView(), Perpetuum.AdminTool.Views, OnReloadClick(), OnSaveClick() (+3 more)

### Community 371 - "Entity (Community 371)"
Cohesion: 0.18
Nodes (11): EntityDetailView.xaml.cs, EntityDetailView(), while(), Perpetuum.AdminTool.Views, OnSaveClick(), OnDeleteEntityClick(), OnPickCategoryClick(), OnDiscardClick() (+3 more)

### Community 369 - "Entity (Community 369)"
Cohesion: 0.35
Nodes (11): RelicZoneConfig.cs, RelicZoneConfig.cs, GetTimeSpan(), GetMax(), CreateRelicZoneConfigFromRecord(), RelicZoneConfig(), RelicZoneConfigRepository(), RelicZoneConfigReader() (+3 more)

### Community 384 - "Entity (Community 384)"
Cohesion: 0.18
Nodes (11): PrivateCorporation.cs, return(), PrivateCorporation(), CancelAllCorporationOrders(), AddMember(), LogTransaction(), CanTransfer(), GetMemberRole() (+3 more)

### Community 383 - "Entity (Community 383)"
Cohesion: 0.35
Nodes (11): IChannelMemberRepository.cs, IChannelMemberRepository.cs, IChannelMemberRepository, Get(), GetAllByCharacter(), HasMembers(), Delete(), Update() (+3 more)

### Community 379 - "Entity (Community 379)"
Cohesion: 0.35
Nodes (11): StoredProcedureConformanceTests.cs, StoredProcedureConformanceTests.cs, RoutineNames(), for(), Perpetuum.Tests.Integration.Schema, ProcedureNameFromDocumentedFileName(), Every_documented_stored_procedure_exists(), DocumentedNames() (+3 more)

### Community 381 - "Entity (Community 381)"
Cohesion: 0.18
Nodes (11): CombatStrategies.cs, TargetClosest(), CombatTargetSelectionStrategy(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, primaryLockSelectionStrategy(), TargetRandom(), TargetWithinOptimal() (+3 more)

### Community 372 - "Entity (Community 372)"
Cohesion: 0.35
Nodes (11): OutpostRelicManager.cs, OutpostRelicManager.cs, RollNextSpawnTime(), OutpostRelicManager(), for(), MakeRelic(), GetNextRelicType(), if() (+3 more)

### Community 368 - "Entity (Community 368)"
Cohesion: 0.18
Nodes (11): GangRepository.cs, Get(), Delete(), DeleteMember(), UpdateMemberRole(), Perpetuum.Groups.Gangs, UpdateLeader(), Update() (+3 more)

### Community 388 - "Entity (Community 388)"
Cohesion: 0.18
Nodes (11): ZoneEnvironmentHandler.cs, Tile, ToDictionary(), ToPosition(), SampleEnvironment(), Perpetuum.Zones.Environments, CollectEnvironmentData(), FromDictionary() (+3 more)

### Community 400 - "Entity (Community 400)"
Cohesion: 0.18
Nodes (11): RemoteControlledCreature.cs, RemoveFromZone(), Scoop(), SetCommandRobot(), SetBandwidthUsage(), Perpetuum.Zones.RemoteControl, IsHostilePlayer(), AddThreat() (+3 more)

### Community 406 - "Entity (Community 406)"
Cohesion: 0.18
Nodes (11): CellCoord.cs, IsNeighbouring(), FromXY(), GetHashCode(), GetNeighbours(), ComputeDistrict(), ToArea(), while() (+3 more)

### Community 399 - "Entity (Community 399)"
Cohesion: 0.18
Nodes (11): ActiveModule.cs, GetLineOfSight(), CreateBeam(), AddProperty(), ActiveModule(), SendModuleStateToPlayer(), ModifyValueByOptimalRange(), if() (+3 more)

### Community 394 - "Entity (Community 394)"
Cohesion: 0.18
Nodes (11): CorporationRoleEx.cs, HasAllRoles(), CleanUpHangarAccess(), GetHighestContainerAccess(), ClearRole(), GetRelatedRemoveAccess(), Perpetuum.Groups.Corporations, SetRole() (+3 more)

### Community 380 - "Entity (Community 380)"
Cohesion: 0.35
Nodes (11): LogEvent.cs, LogEvent.cs, LogEvent.cs, LogEvent(), CorporationTechTreeLogger(), CharacterTechTreeLogger(), Perpetuum.Services.TechTree, LogEventBase() (+3 more)

### Community 382 - "Entity (Community 382)"
Cohesion: 0.18
Nodes (11): ProductionFacility.cs, InitConnected(), OnRemoveFromGame(), return(), GetPricePerSecond(), CreateSystemStorage(), CheckFacilitySlots(), foreach() (+3 more)

### Community 375 - "Entity (Community 375)"
Cohesion: 0.35
Nodes (11): ChannelLogger.cs, ChannelLogger.cs, Log(), ChannelLoggerFactory(), if(), IChannelLogger, ChannelLogger(), MemberLeft() (+3 more)

### Community 396 - "Entity (Community 396)"
Cohesion: 0.35
Nodes (11): NoxModule.cs, NoxModule.cs, AcceptVisitor(), OnError(), ConsumePlasma(), OnAction(), NoxModule(), if() (+3 more)

### Community 350 - "Entity (Community 350)"
Cohesion: 0.18
Nodes (11): Presence.cs, Presence(), if(), OnFlockAdded(), Log(), OnUpdate(), OnFlockRemoved(), foreach() (+3 more)

### Community 363 - "Entity (Community 363)"
Cohesion: 0.18
Nodes (11): MissionLocation.cs, Insert(), ToDictionary(), Perpetuum.Services.MissionEngine.MissionStructures, ToString(), switch(), Init(), FromRecord() (+3 more)

### Community 358 - "Entity (Community 358)"
Cohesion: 0.35
Nodes (11): DynamicSqlQuery.cs, DynamicSqlQuery.cs, while(), Update(), ToDictionary(), InsertAndGetIdentity(), foreach(), CalculateHashCode() (+3 more)

### Community 390 - "Entity (Community 390)"
Cohesion: 0.35
Nodes (11): FakeDb.cs, FakeDb.cs, RowsAffectedFor(), lock(), Install(), Record(), Perpetuum.Tests.Fakes.Data, WhenNonQuery() (+3 more)

### Community 387 - "Entity (Community 387)"
Cohesion: 0.35
Nodes (11): OptionalPropertyCollection.cs, OptionalPropertyCollection.cs, Perpetuum.Units, if(), OnPropertyChanged(), OptionalPropertyCollection, OptionalPropertyChangeEventHandler(), GetEnumerator() (+3 more)

### Community 404 - "Entity (Community 404)"
Cohesion: 0.35
Nodes (11): PerpetuumServerService2.cs, PerpetuumServerService2.cs, ExecuteAsync(), catch(), StartServer(), StopServer(), Perpetuum.ServerService2, PerpetuumServerService2() (+3 more)

### Community 405 - "Entity (Community 405)"
Cohesion: 0.18
Nodes (11): Egg.cs, Exit(), AddSummoner(), BeginSummonState(), Enter(), WaitForSummonersState(), Update(), OnSummonSuccess() (+3 more)

### Community 415 - "Entity (Community 415)"
Cohesion: 0.35
Nodes (11): CombatLogger.cs, CombatLogger.cs, Expired(), CombatLogger(), catch(), if(), Update(), Factory() (+3 more)

### Community 431 - "Entity (Community 431)"
Cohesion: 0.38
Nodes (10): MarketModifyOrder.cs, MarketModifyOrder.cs, using(), if(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketModifyOrder() (+2 more)

### Community 421 - "Entity (Community 421)"
Cohesion: 0.20
Nodes (10): AbstractRelicManager.cs, foreach(), if(), AddRelicToZone(), DoGetRelicListDictionary(), UpdateRelics(), while(), using() (+2 more)

### Community 420 - "Entity (Community 420)"
Cohesion: 0.38
Nodes (10): TradeAccept.cs, TradeAccept.cs, using(), TradeAccept(), CheckTradersAndThrowIfFailed(), Perpetuum.RequestHandlers.Trades, HandleRequest(), lock() (+2 more)

### Community 425 - "Entity (Community 425)"
Cohesion: 0.20
Nodes (10): ScorcherModule.cs, GetDamageBuilder(), OnAction(), ModifyValueByReactorRadiation(), AcceptVisitor(), AddProperty(), foreach(), UnitVisibility() (+2 more)

### Community 423 - "Entity (Community 423)"
Cohesion: 0.20
Nodes (10): IndustrialTurret.cs, Perpetuum.Zones.RemoteControl, catch(), foreach(), OnBeforeRemovedFromZone(), OnUpdate(), IsHostileFor(), SetTurretType() (+2 more)

### Community 422 - "Entity (Community 422)"
Cohesion: 0.38
Nodes (10): Scanner.Intrusion.cs, Scanner.Intrusion.cs, BuildIntrusionPacket(), foreach(), GetRandomModifier(), if(), Perpetuum.Zones.Scanning.Scanners, CalculateTime() (+2 more)

### Community 445 - "Entity (Community 445)"
Cohesion: 0.20
Nodes (10): Flock.cs, CreateMemberInZone(), AddMember(), RemoveMember(), LootGenerator(), OnNpcCreated(), OnAllMembersDead(), if() (+2 more)

### Community 444 - "Entity (Community 444)"
Cohesion: 0.38
Nodes (10): PlantRuleExtensions.cs, PlantRuleExtensions.cs, GetWinnerPlantTypeBasedOnFertility(), if(), Perpetuum.Zones.Terrains.Materials.Plants, GetPlantRule(), for(), foreach() (+2 more)

### Community 419 - "Entity (Community 419)"
Cohesion: 0.20
Nodes (10): EventListenerService.cs, Start(), Stop(), while(), Update(), Perpetuum.Services.EventServices, OnMessageReceived(), AttachListener() (+2 more)

### Community 441 - "Entity (Community 441)"
Cohesion: 0.38
Nodes (10): Db.cs, Db.cs, CreateTransactionAsync(), TransactionScope(), using(), Perpetuum.Data, DbQueryFactory(), Query() (+2 more)

### Community 439 - "Entity (Community 439)"
Cohesion: 0.38
Nodes (10): QuadTreeNode.cs, QuadTreeNode.cs, QuadTreeNode(), for(), Perpetuum.Collections.Spatial, if(), GetItems(), GetNodes() (+2 more)

### Community 436 - "Entity (Community 436)"
Cohesion: 0.38
Nodes (10): RobotHelper.cs, RobotHelper.cs, Perpetuum.Robots, if(), IsSelected(), GetRobot(), LoadRobot(), LoadRobotOrThrow() (+2 more)

### Community 448 - "Entity (Community 448)"
Cohesion: 0.20
Nodes (10): PBSEnergyWell.cs, ToDictionary(), Perpetuum.Zones.PBS.EnergyWell, OnLoadFromDb(), OnInsertToDb(), GetDebugInfo(), OnUpdateToDb(), PBSActiveObjectAction() (+2 more)

### Community 447 - "Entity (Community 447)"
Cohesion: 0.38
Nodes (10): EquipmentSetsView.xaml.cs, EquipmentSetsView.xaml.cs, Perpetuum.AdminTool.Views, OnReloadClick(), OnFirstLoaded(), OnAddThresholdClick(), OnAddMemberClick(), InitializeComponent() (+2 more)

### Community 496 - "Entity (Community 496)"
Cohesion: 0.38
Nodes (10): Ice.cs, Ice.cs, CreditActivator(), Activate(), if(), PerpetuumException(), Perpetuum.Services.MarketEngine, SparkActivator() (+2 more)

### Community 495 - "Entity (Community 495)"
Cohesion: 0.20
Nodes (10): PlayerMoveChecker.cs, StopAndDispose(), Stop(), ProcessQueue(), EnqueueMove(), Create(), Perpetuum.Players, IsUpdateValid() (+2 more)

### Community 494 - "Entity (Community 494)"
Cohesion: 0.38
Nodes (10): RelayInfoBuilder.cs, RelayInfoBuilder.cs, Build(), ToDictionary(), Perpetuum.Services.Relay, Factory(), if(), RelayInfo (+2 more)

### Community 493 - "Entity (Community 493)"
Cohesion: 0.20
Nodes (10): Item.cs, StackTo(), UpdateAllProperties(), Unstack(), if(), AddPropertiesToDictionary(), foreach(), CanStackTo() (+2 more)

### Community 505 - "Entity (Community 505)"
Cohesion: 0.20
Nodes (10): MissionTargetSuccessInfoGenerator.cs, GenerateFakeInfoForFetch(), GenerateFakeInfoForArtifact(), foreach(), GenerateFakeInfoByChoosenPosition(), if(), PickClosestTerminalForProduction(), PickClosestMissionLocation() (+2 more)

### Community 504 - "Entity (Community 504)"
Cohesion: 0.20
Nodes (10): PBSObjectHelper.cs, SetToDeconstruct(), SendNodeUpdate(), if(), OnConstructionLevelChanged(), OnOnlineStatusChanged(), SendAttackAlert(), OnOrphanedStateChanged() (+2 more)

### Community 503 - "Entity (Community 503)"
Cohesion: 0.20
Nodes (10): Entity.cs, OnEnlistTransaction(), OnPropertyChanged(), OnRollbackTransaction(), OnSaveToDb(), foreach(), if(), Entity() (+2 more)

### Community 502 - "Entity (Community 502)"
Cohesion: 0.38
Nodes (10): AggregateFieldExtensions.cs, AggregateFieldExtensions.cs, return(), GetFormula(), if(), IsPublic(), Perpetuum, GetDefaultValue() (+2 more)

### Community 500 - "Entity (Community 500)"
Cohesion: 0.38
Nodes (10): CorporationEffect.cs, CorporationEffect.cs, SetCorporationEid(), SetupEffect(), OnTick(), GetTargets(), CorporationEffect, OnRemoved() (+2 more)

### Community 501 - "Entity (Community 501)"
Cohesion: 0.20
Nodes (10): SparkTeleportRepository.cs, Delete(), Get(), GetAllByCharacter(), Insert(), GetAllByDockingBase(), GetCommon(), Perpetuum.Services.Sparks.Teleports (+2 more)

### Community 481 - "Entity (Community 481)"
Cohesion: 0.38
Nodes (10): ArtifactRepository.cs, ArtifactRepository.cs, GetArtifacts(), ArtifactRepository(), DeleteArtifactsByMissionGuid(), GetArtifactLoots(), GetArtifactInfo(), DeleteArtifact() (+2 more)

### Community 462 - "Entity (Community 462)"
Cohesion: 0.38
Nodes (10): Profiler.cs, Profiler.cs, Perpetuum, action(), for(), if(), CreateUpdateProfiler(), ExecutionTimeOf() (+2 more)

### Community 461 - "Entity (Community 461)"
Cohesion: 0.20
Nodes (10): TcpConnection.cs, Receive(), OnProcessReceivedRawData(), while(), TcpConnection(), OnReceived(), OnHandleSocketException(), if() (+2 more)

### Community 460 - "Entity (Community 460)"
Cohesion: 0.38
Nodes (10): ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit.cs, ZoneCreateTerraformLimit, SetRadiusOnTeleports(), if(), Clear(), for(), HandleRequest() (+2 more)

### Community 459 - "Entity (Community 459)"
Cohesion: 0.38
Nodes (10): AttributeFlagsCatalog.cs, AttributeFlagsCatalog.cs, AttributeFlagsCatalog(), Bit(), if(), IsSet(), Perpetuum.AdminTool.Entities, Set() (+2 more)

### Community 458 - "Entity (Community 458)"
Cohesion: 0.20
Nodes (10): InterzonePresence.cs, ResetDynamicDespawnTimer(), ToString(), RemoveFlock(), foreach(), OnUpdate(), OnFlockAdded(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences (+2 more)

### Community 457 - "Entity (Community 457)"
Cohesion: 0.38
Nodes (10): CharacterWalletHelper.cs, CharacterWalletHelper.cs, walletFactory(), if(), TransferCredit(), Perpetuum.Accounting.Characters, SubtractFromWallet(), GetWallet() (+2 more)

### Community 454 - "Entity (Community 454)"
Cohesion: 0.38
Nodes (10): ThreadLock.cs, ThreadLock.cs, if(), Dispose(), Read(), ReadLock(), Write(), WriteLock() (+2 more)

### Community 453 - "Entity (Community 453)"
Cohesion: 0.38
Nodes (10): RemoteSensorBoosterModule.cs, RemoteSensorBoosterModule.cs, SetupEffect(), RemoteSensorBoosterModule(), OnError(), AddProperty(), CanApplyEffect(), if() (+2 more)

### Community 452 - "Entity (Community 452)"
Cohesion: 0.38
Nodes (10): ZoneConfiguration.cs, ZoneConfiguration.cs, GetAll(), foreach(), Perpetuum.Zones, ZoneConfigurationReader(), ToString(), IZoneConfigurationReader (+2 more)

### Community 451 - "Entity (Community 451)"
Cohesion: 0.20
Nodes (10): TechTreeNode.cs, while(), Traverse(), ToDictionary(), CreateFromDataRecord(), GetHashCode(), Perpetuum.Services.TechTree, GetEnablerExtension() (+2 more)

### Community 450 - "Entity (Community 450)"
Cohesion: 0.38
Nodes (10): ZoneTicket.cs, ZoneTicket.cs, using(), if(), Encrypt(), Perpetuum.Zones, GetCharacterFromEncryptedTicket(), TryDecrypt() (+2 more)

### Community 463 - "Entity (Community 463)"
Cohesion: 0.38
Nodes (10): Rc4.cs, Rc4.cs, Encrypt(), Crypt(), Decrypt(), Rc4(), Rc4InitializeByte(), Perpetuum (+2 more)

### Community 473 - "Entity (Community 473)"
Cohesion: 0.38
Nodes (10): ZonesModule.cs, ZonesModule.cs, if(), foreach(), WeatherEventListener(), ZonesModule, StrongholdPlayerStateManager(), Perpetuum.Bootstrapper.Modules (+2 more)

### Community 472 - "Entity (Community 472)"
Cohesion: 0.38
Nodes (10): FileLogger.cs, FileLogger.cs, Perpetuum.Log.Loggers, while(), Factory(), catch(), Flush(), FileLogger() (+2 more)

### Community 476 - "Entity (Community 476)"
Cohesion: 0.38
Nodes (10): TeleportDescriptionRepository.cs, TeleportDescriptionRepository.cs, UpdateActive(), TeleportDescriptionRepository(), if(), CreateTeleportDescriptionFromRecord(), Insert(), GetAll() (+2 more)

### Community 475 - "Entity (Community 475)"
Cohesion: 0.20
Nodes (10): ActiveModule.Ammo.cs, InitAmmo(), Perpetuum.Modules, UnequipAmmoToContainer(), VisitAmmo(), GetAmmo(), CheckLoadableAmmo(), ConsumeAmmo() (+2 more)

### Community 474 - "Entity (Community 474)"
Cohesion: 0.20
Nodes (10): TransportAssignment.cs, PaybackReward(), DeleteFromDb(), GetLocalPublicContainer(), if(), PaybackHalfCollateral(), PaybackCollateral(), WriteLog() (+2 more)

### Community 467 - "Entity (Community 467)"
Cohesion: 0.38
Nodes (10): AreaBomb.cs, AreaBomb.cs, IsHostileFor(), AcceptVisitor(), AreaBomb, if(), Initialize(), foreach() (+2 more)

### Community 466 - "Entity (Community 466)"
Cohesion: 0.42
Nodes (10): SetItemName.cs, SetItemName.cs, SetItemName.cs, using(), SetItemName, HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 465 - "Entity (Community 465)"
Cohesion: 0.38
Nodes (10): FittingPresetRequestHandler.cs, FittingPresetRequestHandler.cs, SendAllPresetsToCharacter(), Sender(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), CharacterFittingPresetRepository(), CorporationFittingPresetRepository() (+2 more)

### Community 418 - "Entity (Community 418)"
Cohesion: 0.20
Nodes (10): Robot.Properties.cs, Perpetuum.Robots, UpdateRelatedProperties(), GetPropertyModifier(), BuildPropertiesDictionary(), CamouflageUpdate(), CamouflageBonus(), CheckPowerGridForModule() (+2 more)

### Community 497 - "Entity (Community 497)"
Cohesion: 0.38
Nodes (10): ZoneSectorList.cs, ZoneSectorList.cs, ZoneSector, HandleRequest(), ToDictionary(), if(), LoadAll(), Perpetuum.RequestHandlers (+2 more)

### Community 446 - "Entity (Community 446)"
Cohesion: 0.20
Nodes (10): DbQuery.cs, using(), SetParameters(), ExecuteSingleRow(), ExecuteNonQuery(), return(), DbConnectionFactory(), Perpetuum.Data (+2 more)

### Community 490 - "Entity (Community 490)"
Cohesion: 0.20
Nodes (10): ProductionLine.cs, GetDecalibratedEfficiencies(), ProductionLine(), return(), IsActive(), if(), LoadByProductionId(), SetRounds() (+2 more)

### Community 437 - "Entity (Community 437)"
Cohesion: 0.38
Nodes (10): RobotTemplateEditorRepository.cs, RobotTemplateEditorRepository.cs, ToInt(), if(), LoadAllAsync(), Perpetuum.AdminTool.Templates, RobotTemplateEditorRepository(), ToLong() (+2 more)

### Community 443 - "Entity (Community 443)"
Cohesion: 0.20
Nodes (10): Layer.cs, CopyAreaToByteArray(), SetArea(), Perpetuum.Zones.Terrains, fixed(), GetValue(), GetArea(), if() (+2 more)

### Community 442 - "Entity (Community 442)"
Cohesion: 0.20
Nodes (10): BinaryStream.cs, for(), BinaryStream(), ReadBytes(), if(), AppendInt(), AppendByte(), AppendGuid() (+2 more)

### Community 432 - "Entity (Community 432)"
Cohesion: 0.20
Nodes (10): ZoneExtensions.Environment.cs, CleanEnvironmentByUnit(), CleanBlockingByDefinition(), BlockingInfo(), DrawEnvironmentByDefinitionAndPosition(), DrawEnvironmentByUnit(), DrawBlockingByDefinition(), DrawEnvironmentForDecor() (+2 more)

### Community 428 - "Entity (Community 428)"
Cohesion: 0.38
Nodes (10): EntityDefaultRow.cs, EntityDefaultRow.cs, EntityDefaultSnapshot, EntityDefaultRow(), CreateNew(), ApplySnapshot(), Perpetuum.AdminTool.Entities, RefreshOriginalFromCurrent() (+2 more)

### Community 427 - "Entity (Community 427)"
Cohesion: 0.20
Nodes (10): NpcReinforcementSpawner.cs, Perpetuum.Services.EventServices.EventProcessors.NpcSpawnEventHandlers, GetNextWave(), CheckState(), ExpireWave(), GetActiveReinforcments(), FindSpawnPosition(), CheckReinforcements() (+2 more)

### Community 426 - "Entity (Community 426)"
Cohesion: 0.20
Nodes (10): SeasonDetailViewModel.cs, if(), IsCategoryMatch(), ObjectiveFilterOption(), ScoringModeOption(), OnPropertyChanged(), catch(), BuildMaterialLists() (+2 more)

### Community 424 - "Entity (Community 424)"
Cohesion: 0.20
Nodes (10): PlantSeedDeployer.cs, PlaceConcreteOrThrow(), IsWallAmountMatch(), IsPositionValidForPlantingOrThrow(), IsWallConditionsMatch(), PutPlantOrThrow(), PlantSeedDeployer(), if() (+2 more)

### Community 434 - "Entity (Community 434)"
Cohesion: 0.38
Nodes (10): UserZoneUnitRepository.cs, UserZoneUnitRepository.cs, Perpetuum.Zones.ZoneEntityRepositories, Delete(), foreach(), Insert(), GetAll(), if() (+2 more)

### Community 435 - "Entity (Community 435)"
Cohesion: 0.38
Nodes (10): AccountWallet.cs, AccountWallet.cs, OnCommited(), OnBalanceUpdating(), if(), GetBalance(), AccountWallet(), PerpetuumException() (+2 more)

### Community 491 - "Entity (Community 491)"
Cohesion: 0.38
Nodes (10): OptionsVisualPanelViewModel.cs, OptionsVisualPanelViewModel.cs, HasDuplicateConfigColumns(), foreach(), AddConfigRow(), Perpetuum.AdminTool.NewItem, LoadFromClone(), Initialize() (+2 more)

### Community 488 - "Entity (Community 488)"
Cohesion: 0.20
Nodes (10): PmpNatDevice.cs, UnregisterMapping(), ToString(), catch(), PmpNatDevice(), GetAllMappingsAsync(), GetExternalIPAsync(), GetSpecificMappingAsync() (+2 more)

### Community 489 - "Entity (Community 489)"
Cohesion: 0.38
Nodes (10): PropertyModifiersPanelViewModel.cs, PropertyModifiersPanelViewModel.cs, AddAggModRow(), AddModPropertyRow(), Initialize(), LoadFromClone(), RemoveAggModRow(), RemoveModPropertyRow() (+2 more)

### Community 486 - "Entity (Community 486)"
Cohesion: 0.38
Nodes (10): MainWindow.xaml.cs, MainWindow.xaml.cs, InitializeComponent(), Close(), catch(), MainWindow(), OnCommitClick(), Perpetuum.AdminTool.Views (+2 more)

### Community 485 - "Entity (Community 485)"
Cohesion: 0.20
Nodes (10): ExpiringPBSDockingBase.cs, Kill(), Perpetuum.Zones.PBS.DockingBases, JoinChannel(), SetDeconstructionRight(), OnUpdate(), OnEnterZone(), IsDeconstructAllowed() (+2 more)

### Community 484 - "Entity (Community 484)"
Cohesion: 0.20
Nodes (10): CombatAI.cs, UpdatePrimaryTarget(), UpdateHostiles(), while(), SetLockForHostile(), BuildPath(), CombatAI(), ProcessHostiles() (+2 more)

### Community 498 - "Entity (Community 498)"
Cohesion: 0.38
Nodes (10): RobotTemplateRepository.cs, RobotTemplateRepository.cs, RobotTemplateRepository(), Update(), Perpetuum.Items.Templates, Insert(), GetAll(), Get() (+2 more)

### Community 499 - "Entity (Community 499)"
Cohesion: 0.42
Nodes (10): PackItems.cs, PackItems.cs, PackItems.cs, HandleRequest(), PackItems(), using(), Perpetuum.RequestHandlers, CheckFieldTerminalRange() (+2 more)

### Community 456 - "Entity (Community 456)"
Cohesion: 0.38
Nodes (10): IZone.cs, IZone.cs, Perpetuum.Zones, SetGang(), IZone, RemoveUnit(), GetUnit(), Enter() (+2 more)

### Community 455 - "Entity (Community 455)"
Cohesion: 0.42
Nodes (10): UnpackItems.cs, UnpackItems.cs, UnpackItems.cs, using(), UnpackItems, HandleRequest(), CheckContainerType(), Perpetuum.RequestHandlers (+2 more)

### Community 477 - "Entity (Community 477)"
Cohesion: 0.20
Nodes (10): ProductionDataAccessExtensions.cs, IsPrototypeDefinition(), GetResultingDefinitionFromCalibrationDefinition(), IsItemResearchable(), Perpetuum.Services.ProductionEngine, GetProductionPriceModifier(), GetOriginalDefinitionFromPrototype(), GetItemReserchLevelByCalibrationProgram() (+2 more)

### Community 478 - "Entity (Community 478)"
Cohesion: 0.38
Nodes (10): BonusesPanelViewModel.cs, BonusesPanelViewModel.cs, AddRow(), foreach(), HasDuplicates(), RemoveRow(), Perpetuum.AdminTool.NewRobot, LoadFromClone() (+2 more)

### Community 449 - "Entity (Community 449)"
Cohesion: 0.20
Nodes (10): EntitiesView.xaml.cs, EntitiesView(), InitializeComponent(), OnNewEntityClick(), OnCategoryTreeSelectedItemChanged(), OnApplyCategoryClick(), Perpetuum.AdminTool.Views, while() (+2 more)

### Community 480 - "Entity (Community 480)"
Cohesion: 0.20
Nodes (10): InsuraceFacility.cs, GetFeeExtensionBonus(), catch(), GetFacilityInfo(), RealMaxSlotsPerCharacter(), GetSlotExtensionBonus(), InsuranceQuery(), GetInsuranceDays() (+2 more)

### Community 479 - "Entity (Community 479)"
Cohesion: 0.38
Nodes (10): IVolunteerCEOService.cs, IVolunteerCEOService.cs, Perpetuum.Groups.Corporations, TakeOverCeoRole(), SendVolunteerStatusToMembers(), IVolunteerCEOService, GetVolunteer(), GetExpiredVolunteers() (+2 more)

### Community 483 - "Entity (Community 483)"
Cohesion: 0.20
Nodes (10): NewItemDialog.xaml.cs, PickCalibrationCategory_Click(), Perpetuum.AdminTool.Views, NewItemDialog(), PickAttributeMain_Click(), InitializeComponent(), OnPreviewKeyDown(), PickPrototypeCategory_Click() (+2 more)

### Community 487 - "Entity (Community 487)"
Cohesion: 0.38
Nodes (10): FakeDbConnection.cs, FakeDbConnection.cs, ChangeDatabase(), BeginTransaction(), FakeDbConnection(), Perpetuum.Tests.Fakes.Data, Dispose(), Open() (+2 more)

### Community 492 - "Entity (Community 492)"
Cohesion: 0.38
Nodes (10): MissionBonusCollector.cs, MissionBonusCollector.cs, ToDictionary(), GetBonusWithConditions(), RemoveBonus(), MissionBonusCollector, foreach(), Perpetuum.Services.MissionEngine.MissionBonusObjects (+2 more)

### Community 464 - "Entity (Community 464)"
Cohesion: 0.38
Nodes (10): Beam.cs, Beam.cs, Start(), if(), Dispose(), Perpetuum.Zones.Beams, BeamExpiredCallback(), NewBuilder() (+2 more)

### Community 417 - "Entity (Community 417)"
Cohesion: 0.20
Nodes (10): PointExtensions.cs, foreach(), for(), Vector2(), Point(), Position(), ToPosition(), if() (+2 more)

### Community 416 - "Entity (Community 416)"
Cohesion: 0.20
Nodes (10): PBSTurret.cs, WarmUpCoreState(), PBSTurret(), OnUpdate(), IsHostileCorporation(), IsHostile(), Enter(), EnergyStateFactory() (+2 more)

### Community 429 - "Entity (Community 429)"
Cohesion: 0.20
Nodes (10): ZoneMissionInProgress.cs, CreateFromProgressUpdate(), ToString(), Init(), SetCurrentTargetOrder(), LoadZoneTargets(), Perpetuum.Services.MissionEngine.Missions, GetRunningMissionsSql() (+2 more)

### Community 433 - "Entity (Community 433)"
Cohesion: 0.20
Nodes (10): TranslationStore.cs, TryAddKey(), TryAddLanguage(), while(), UnusedLanguages(), Save(), RemoveRow(), Load() (+2 more)

### Community 471 - "Entity (Community 471)"
Cohesion: 0.38
Nodes (10): MissionProcessorFinishedMissions.cs, MissionProcessorFinishedMissions.cs, ResetFinishedMissionsOnServer(), GetFinishedPeriodicMissions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, if(), GetSuccessfullyFinishedMissions(), GetFinishedAndLastMissions() (+2 more)

### Community 470 - "Entity (Community 470)"
Cohesion: 0.38
Nodes (10): RobotTemplateRow.cs, RobotTemplateRow.cs, RobotTemplateRow(), RobotTemplateSnapshot, RefreshOriginalFromCurrent(), OnIsQueuedChanged(), ApplySnapshot(), CreateNew() (+2 more)

### Community 469 - "Entity (Community 469)"
Cohesion: 0.38
Nodes (10): MarketCleanUpService.cs, MarketCleanUpService.cs, Update(), if(), Perpetuum.Services.MarketEngine, MarketCleanUpService(), foreach(), CleanUp() (+2 more)

### Community 468 - "Entity (Community 468)"
Cohesion: 0.38
Nodes (10): SeasonModels.cs, SeasonModels.cs, SeasonObjective, SeasonTier, SeasonPackageItem, SeasonLeaderboardReward, SeasonActivityRate, Season (+2 more)

### Community 438 - "Entity (Community 438)"
Cohesion: 0.20
Nodes (10): TerraformHandler.cs, DequeueTerraformingOperations(), AffectedTile(), while(), foreach(), ProcessAffectedPositions(), if(), TerraformHandler() (+2 more)

### Community 440 - "Entity (Community 440)"
Cohesion: 0.38
Nodes (10): SocialConfirmPendingFriendRequest.cs, SocialConfirmPendingFriendRequest.cs, if(), HandleRequest(), CreateMessageToClient(), PerpetuumException(), switch(), using() (+2 more)

### Community 482 - "Entity (Community 482)"
Cohesion: 0.38
Nodes (10): IReadOnlyRepository.cs, IReadOnlyRepository.cs, IRepository, IReadOnlyRepository, Update(), Insert(), Perpetuum, GetAll() (+2 more)

### Community 430 - "Entity (Community 430)"
Cohesion: 0.38
Nodes (10): ShieldGeneratorModule.cs, ShieldGeneratorModule.cs, AcceptVisitor(), AddProperty(), Perpetuum.Modules.EffectModules, if(), UpdateProperty(), switch() (+2 more)

### Community 512 - "Entity (Community 512)"
Cohesion: 0.22
Nodes (9): Gate.cs, UseGateWithCharacter(), using(), if(), OpenOrClose(), Gate(), DeleteAndCleanUp(), for() (+1 more)

### Community 513 - "Entity (Community 513)"
Cohesion: 0.22
Nodes (9): MissileWeaponModule.cs, AcceptVisitor(), UpdateProperty(), CalculateValue(), Perpetuum.Modules.Weapons, GetDamageBuilder(), CheckAccuracy(), switch() (+1 more)

### Community 511 - "Entity (Community 511)"
Cohesion: 0.42
Nodes (9): EccmModule.cs, EccmModule.cs, UpdateAllProperties(), OnAction(), CreateEffect(), EccmModule(), if(), GetProperties() (+1 more)

### Community 618 - "Entity (Community 618)"
Cohesion: 0.22
Nodes (9): LoginQueueService.cs, catch(), foreach(), Stop(), Update(), Start(), Perpetuum.Services.Relay, RefreshQueue() (+1 more)

### Community 617 - "Entity (Community 617)"
Cohesion: 0.22
Nodes (9): RandomMission.cs, Perpetuum.Services.MissionEngine.Missions, IsExistingIndex(), ToString(), foreach(), LoadIssuer(), CoinQuantity(), AcceptVisitor() (+1 more)

### Community 621 - "Entity (Community 621)"
Cohesion: 0.42
Nodes (9): ICharacterSocial.cs, ICharacterSocial.cs, SetFriendSocialState(), Perpetuum.Services.Social, RemoveFriend(), GetFriendSocialState(), GetFriends(), ICharacterSocial (+1 more)

### Community 614 - "Entity (Community 614)"
Cohesion: 0.22
Nodes (9): TransactionLogEventBuilder.cs, SetInvolvedCharacter(), SetCreditBalance(), Perpetuum.Common.Loggers.Transaction, SetCharacter(), SetCreditChange(), Build(), SetTransactionType() (+1 more)

### Community 616 - "Entity (Community 616)"
Cohesion: 0.42
Nodes (9): IGangRepository.cs, IGangRepository.cs, IGangRepository, GetGangIDByMember(), DeleteMember(), UpdateLeader(), Perpetuum.Groups.Gangs, UpdateMemberRole() (+1 more)

### Community 615 - "Entity (Community 615)"
Cohesion: 0.42
Nodes (9): ReprocessSession.cs, ReprocessSession.cs, ReprocessSession(), WriteSessionToSql(), GetQueryDictionary(), AddMember(), Factory(), foreach() (+1 more)

### Community 510 - "Entity (Community 510)"
Cohesion: 0.42
Nodes (9): SeasonActivityRateRow.cs, SeasonActivityRateRow.cs, OnUnitScaleChanged(), if(), OnActivityTypeChanged(), OnPointsPerUnitChanged(), GetEffectiveRateLabel(), OnPropertyChanged() (+1 more)

### Community 508 - "Entity (Community 508)"
Cohesion: 0.42
Nodes (9): PBSStandingControlledHelper.cs, PBSStandingControlledHelper.cs, IHaveStandingLimit, if(), AddStandingInfoToDictonary(), Perpetuum.Zones.PBS, ToString(), PBSStandingController() (+1 more)

### Community 507 - "Entity (Community 507)"
Cohesion: 0.42
Nodes (9): CombatLogSaver.cs, CombatLogSaver.cs, Save(), CreateReportData(), if(), CombatLogSaver(), Perpetuum.Zones.CombatLogs, foreach() (+1 more)

### Community 506 - "Entity (Community 506)"
Cohesion: 0.42
Nodes (9): ItemEnablerExtensionChecker.cs, ItemEnablerExtensionChecker.cs, if(), Perpetuum.Items, CheckItemEnablerExtensions(), ItemEnablerExtensionChecker(), Visit(), CheckExtensions() (+1 more)

### Community 599 - "Entity (Community 599)"
Cohesion: 0.22
Nodes (9): GenxyString.cs, IsEmpty(), GetHashCode(), FromObject(), FromDictionary(), string(), ToDictionary(), ToString() (+1 more)

### Community 598 - "Entity (Community 598)"
Cohesion: 0.42
Nodes (9): ChatEcho.cs, ChatEcho.cs, Perpetuum.Services.EventServices, HandleMessage(), ChatEcho(), NpcChatEcho(), if(), DirectMessenger() (+1 more)

### Community 595 - "Entity (Community 595)"
Cohesion: 0.42
Nodes (9): EffectHelper.cs, EffectHelper.cs, GetEffectInfosDictionary(), foreach(), GetEffectInfo(), GetEffectDefaultModifiersDictionary(), EffectHelper(), GetEffectDefaultModifiers() (+1 more)

### Community 575 - "Entity (Community 575)"
Cohesion: 0.42
Nodes (9): AutoMarketViewModel.cs, AutoMarketViewModel.cs, LoadAsync(), catch(), CanRefreshNow(), AutoMarketViewModel(), Perpetuum.AdminTool.ViewModels, RefreshNow() (+1 more)

### Community 574 - "Entity (Community 574)"
Cohesion: 0.42
Nodes (9): PublicContainer.cs, PublicContainer.cs, return(), Perpetuum.Containers, if(), CreateWithRandomEID(), AcceptVisitor(), GetOrThrow() (+1 more)

### Community 577 - "Entity (Community 577)"
Cohesion: 0.42
Nodes (9): CreateItemRequestHandler.cs, CreateItemRequestHandler.cs, using(), CreateItemRequestHandler(), Perpetuum.RequestHandlers, HandleRequest(), if(), GetTargetContainer() (+1 more)

### Community 580 - "Entity (Community 580)"
Cohesion: 0.42
Nodes (9): Scanner.OneTile.cs, Scanner.OneTile.cs, if(), Perpetuum.Zones.Scanning.Scanners, using(), foreach(), OnMineralScanned(), Visit() (+1 more)

### Community 579 - "Entity (Community 579)"
Cohesion: 0.42
Nodes (9): IntrusionSiteInfo.cs, IntrusionSiteInfo.cs, SaveToDb(), ToDictionary(), SetOwner(), Perpetuum.Zones.Intrusion, Get(), IntrusionSiteInfo() (+1 more)

### Community 582 - "Entity (Community 582)"
Cohesion: 0.42
Nodes (9): SeasonsView.xaml.cs, SeasonsView.xaml.cs, OnLoaded(), InitializeComponent(), if(), RequestBack(), SeasonsView(), OnReloadClick() (+1 more)

### Community 581 - "Entity (Community 581)"
Cohesion: 0.42
Nodes (9): TradeService.cs, TradeService.cs, TradeService, if(), AddTrade(), ClearTrade(), GetTrade(), Perpetuum.Services.Trading (+1 more)

### Community 591 - "Entity (Community 591)"
Cohesion: 0.42
Nodes (9): CorporationApplicationExtensions.cs, CorporationApplicationExtensions.cs, ToDictionary(), GetApplications(), Perpetuum.Groups.Corporations.Applications, GetCorporationApplications(), GetApplicationsByCharacter(), foreach() (+1 more)

### Community 590 - "Entity (Community 590)"
Cohesion: 0.22
Nodes (9): DefaultCorporationDataCache.cs, GetIndustrialCorpByAlliance(), LoadAllianceInfo(), IsCorporationDefault(), SelectOpposingAlliance(), if(), GetAllianceEidByPostFix(), GetAllDefaultCorporationEid() (+1 more)

### Community 593 - "Entity (Community 593)"
Cohesion: 0.22
Nodes (9): MineralLayer.cs, GenerateNewNode(), foreach(), AddNode(), RunAction(), GetNodesByArea(), WriteLog(), if() (+1 more)

### Community 592 - "Entity (Community 592)"
Cohesion: 0.22
Nodes (9): MessageBuilder.cs, ToCorporation(), WithError(), MessageBuilder(), SetData(), SetCommand(), if(), ToCharacters() (+1 more)

### Community 587 - "Entity (Community 587)"
Cohesion: 0.22
Nodes (9): SupportAI.cs, BuildPath(), UpdateMovement(), if(), foreach(), SupportAI(), EnsureLock(), RunSupportModules() (+1 more)

### Community 586 - "Entity (Community 586)"
Cohesion: 0.22
Nodes (9): StandingHandler.cs, SetStanding(), StandingsHolder(), StandingHandler(), SendStandingDataChangedToHosts(), if(), GetOrAddStandingHolder(), foreach() (+1 more)

### Community 585 - "Entity (Community 585)"
Cohesion: 0.42
Nodes (9): ProductionComponent.cs, ProductionComponent.cs, ToDictionary(), switch(), Perpetuum.Services.ProductionEngine, EffectiveAmount(), IsSkipped(), ProductionLiveComponent (+1 more)

### Community 576 - "Entity (Community 576)"
Cohesion: 0.42
Nodes (9): TechTreeLogger.cs, TechTreeLogger.cs, WriteLog(), GetLogEventRecords(), GetAll(), values(), if(), Perpetuum.Services.TechTree (+1 more)

### Community 573 - "Entity (Community 573)"
Cohesion: 0.42
Nodes (9): CategoryFlagsPickerWindow.xaml.cs, CategoryFlagsPickerWindow.xaml.cs, OnDoubleClick(), InitializeComponent(), OnCancelClick(), OnOkClick(), Perpetuum.AdminTool.Views, if() (+1 more)

### Community 604 - "Entity (Community 604)"
Cohesion: 0.22
Nodes (9): RelicLoot.cs, RelicLootReader, GetRelicLoots(), GenerateLoot(), IRelicLoot, HasValidLoots(), Perpetuum.Services.Relics, CreateRelicLootFromRecord() (+1 more)

### Community 520 - "Entity (Community 520)"
Cohesion: 0.42
Nodes (9): ChannelBanRepository.cs, ChannelBanRepository.cs, Ban(), UnBanAll(), Perpetuum.Services.Channels, UnBan(), IsBanned(), GetBannedCharacters() (+1 more)

### Community 519 - "Entity (Community 519)"
Cohesion: 0.42
Nodes (9): SeasonRow.cs, SeasonRow.cs, RefreshOriginalFromCurrent(), SeasonSnapshot, SeasonRow(), Perpetuum.AdminTool.Seasons, CreateNew(), ApplySnapshot() (+1 more)

### Community 527 - "Entity (Community 527)"
Cohesion: 0.22
Nodes (9): ItemProperty.cs, Update(), NullProperty(), OnPropertyChanged(), OnAfterPropertyChanging(), SetValue(), OnPropertyChanging(), CalculateValue() (+1 more)

### Community 543 - "Entity (Community 543)"
Cohesion: 0.42
Nodes (9): PerpetuumException.cs, PerpetuumException.cs, foreach(), if(), Create(), ToString(), PerpetuumException(), SetData() (+1 more)

### Community 542 - "Entity (Community 542)"
Cohesion: 0.42
Nodes (9): HunterPatrolAI.cs, HunterPatrolAI.cs, Update(), ToHunterApproachAI(), if(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Enter(), HunterPatrolAI() (+1 more)

### Community 544 - "Entity (Community 544)"
Cohesion: 0.42
Nodes (9): PresenceChanges.cs, PresenceChanges.cs, foreach(), RawSqlChange(), if(), Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildDelete() (+1 more)

### Community 545 - "Entity (Community 545)"
Cohesion: 0.22
Nodes (9): LayerHelper.cs, SetConcreteCircle(), CreateGarden(), ClearConcreteCircle(), foreach(), Perpetuum.Zones.Terrains, ClearPlantsCircle(), action() (+1 more)

### Community 562 - "Entity (Community 562)"
Cohesion: 0.42
Nodes (9): Authenticator.cs, Authenticator.cs, AuthenticateAsync(), if(), ToSha1(), Perpetuum.AdminTool.Data, AuthOutcome, catch() (+1 more)

### Community 561 - "Entity (Community 561)"
Cohesion: 0.42
Nodes (9): PBSMakeConnection.cs, PBSMakeConnection.cs, Perpetuum.RequestHandlers.Zone.PBS, if(), PBSMakeConnection, using(), foreach(), catch() (+1 more)

### Community 570 - "Entity (Community 570)"
Cohesion: 0.42
Nodes (9): NpcReinforcementWave.cs, NpcReinforcementWave.cs, ReferenceEquals(), DeactivatePresence(), IsActivePresence(), NpcReinforcementWave(), Perpetuum.Zones.NpcSystem.Reinforcements, ToString() (+1 more)

### Community 566 - "Entity (Community 566)"
Cohesion: 0.42
Nodes (9): NpcLootChanges.cs, NpcLootChanges.cs, Perpetuum.AdminTool.Editing, ComputeBulkChanges(), foreach(), BuildInsert(), BuildDelete(), if() (+1 more)

### Community 565 - "Entity (Community 565)"
Cohesion: 0.42
Nodes (9): FittingPreset.cs, FittingPreset.cs, Perpetuum.Robots.Fitting, if(), ToGenxyString(), ToDictionary(), ModuleInfo(), CreateFrom() (+1 more)

### Community 558 - "Entity (Community 558)"
Cohesion: 0.42
Nodes (9): MineralScanResultItem.cs, MineralScanResultItem.cs, Create(), Perpetuum.Zones.Scanning.Results, MineralScanResultItem(), return(), ToDictionary(), ToScanResult() (+1 more)

### Community 557 - "Entity (Community 557)"
Cohesion: 0.22
Nodes (9): TerraformingOperation.cs, VisitTerraformingOperation(), ProcessAreaHelper(), return(), if(), DoTerraform(), FillBufferWithCurrentAltitude(), AcceptVisitor() (+1 more)

### Community 551 - "Entity (Community 551)"
Cohesion: 0.42
Nodes (9): TerrainsModule.cs, TerrainsModule.cs, ArgumentOutOfRangeException(), Load(), TerrainsModule, Perpetuum.Bootstrapper.Modules, switch(), foreach() (+1 more)

### Community 550 - "Entity (Community 550)"
Cohesion: 0.42
Nodes (9): IZoneEnterQueueService.cs, IZoneEnterQueueService.cs, RemovePlayer(), SendReplyCommand(), Perpetuum.Zones, IZoneEnterQueueService, GetQueueInfoDictionary(), EnqueuePlayer() (+1 more)

### Community 556 - "Entity (Community 556)"
Cohesion: 0.22
Nodes (9): FieldReactorStabilizerEffectGenerator.cs, ApplyEffect(), SetDespawnTime(), Perpetuum.Zones.FieldEffectGenerators, OnUpdate(), CheckDeploymentAndThrow(), foreach(), OnEnterZone() (+1 more)

### Community 555 - "Entity (Community 555)"
Cohesion: 0.22
Nodes (9): Mission.cs, InitIssuer(), Mission(), switch(), if(), LoadIssuer(), GenerateMissionFromRecord(), ArgumentOutOfRangeException() (+1 more)

### Community 522 - "Entity (Community 522)"
Cohesion: 0.42
Nodes (9): MissionStructure.cs, MissionStructure.cs, if(), AcceptVisitor(), CreateSuccessBeam(), CreateInteractionBeam(), IsBeamPublic(), MissionStructure() (+1 more)

### Community 531 - "Entity (Community 531)"
Cohesion: 0.42
Nodes (9): ItemSqlBuilder.cs, ItemSqlBuilder.cs, Perpetuum.AdminTool.NewItem, Build(), AppendEntityInsert(), foreach(), FormatConfigValue(), if() (+1 more)

### Community 530 - "Entity (Community 530)"
Cohesion: 0.42
Nodes (9): TerrainControlInfo.cs, TerrainControlInfo.cs, return(), TerrainControlInfo, SetFlags(), Perpetuum.Zones.Terrains, ClearAllConcrete(), HasFlags() (+1 more)

### Community 608 - "Entity (Community 608)"
Cohesion: 0.42
Nodes (9): IChannelBanRepository.cs, IChannelBanRepository.cs, UnBan(), Ban(), Perpetuum.Services.Channels, IChannelBanRepository, IsBanned(), GetBannedCharacters() (+1 more)

### Community 607 - "Entity (Community 607)"
Cohesion: 0.42
Nodes (9): IntervalTimer.cs, IntervalTimer.cs, IntervalTimer(), IsPassed(), Reset(), Update(), Perpetuum.Timers, if() (+1 more)

### Community 613 - "Entity (Community 613)"
Cohesion: 0.22
Nodes (9): EntityDynamicProperties.cs, Set(), Contains(), Clear(), EntityDynamicProperties, return(), Remove(), Perpetuum.EntityFramework (+1 more)

### Community 594 - "Entity (Community 594)"
Cohesion: 0.42
Nodes (9): FlockExtensions.cs, FlockExtensions.cs, Perpetuum.Zones.NpcSystem.Flocks, GetFlock(), foreach(), MembersCount(), GetFlockOrThrow(), GetMembers() (+1 more)

### Community 589 - "Entity (Community 589)"
Cohesion: 0.22
Nodes (9): TeleportUse.cs, GetTeleportDescription(), GetTeleport(), CreateTeleportStrategy(), VisitMobileWorldTeleport(), VisitMobileStrongholdTeleport(), using(), Perpetuum.RequestHandlers.Zone (+1 more)

### Community 588 - "Entity (Community 588)"
Cohesion: 0.42
Nodes (9): ChannelRepository.cs, ChannelRepository.cs, Update(), Insert(), ChannelRepository(), Channel(), GetAll(), Delete() (+1 more)

### Community 584 - "Entity (Community 584)"
Cohesion: 0.42
Nodes (9): Scanner.Directional.cs, Scanner.Directional.cs, Perpetuum.Zones.Scanning.Scanners, foreach(), BuildPacket(), OnMineralScanned(), if(), Visit() (+1 more)

### Community 583 - "Entity (Community 583)"
Cohesion: 0.22
Nodes (9): PBSHighwayNode.cs, ActiveEnergyState(), WarmUpEnergyState(), foreach(), if(), PBSHighwayNode(), Enter(), RefreshAll() (+1 more)

### Community 578 - "Entity (Community 578)"
Cohesion: 0.22
Nodes (9): EPBonusEventService.cs, Stop(), Update(), GetTimeRemained(), Perpetuum.Services.EventServices, Start(), SetEvent(), GetBonus() (+1 more)

### Community 609 - "Entity (Community 609)"
Cohesion: 0.42
Nodes (9): ResearchKit.cs, ResearchKit.cs, IsMatchingWithItem(), GetCalibrationDefaults(), if(), GetResearchLevelByDefinition(), GetResearchLevel(), ResearchKit() (+1 more)

### Community 536 - "Entity (Community 536)"
Cohesion: 0.42
Nodes (9): StatsPanelViewModel.cs, StatsPanelViewModel.cs, HasDuplicateFields(), foreach(), AddRow(), RemoveRow(), LoadFromClone(), Perpetuum.AdminTool.NewItem (+1 more)

### Community 535 - "Entity (Community 535)"
Cohesion: 0.42
Nodes (9): AutoMarketConfigViewModel.cs, AutoMarketConfigViewModel.cs, Perpetuum.AdminTool.ViewModels, foreach(), catch(), LoadAsync(), if(), AutoMarketConfigViewModel() (+1 more)

### Community 538 - "Entity (Community 538)"
Cohesion: 0.42
Nodes (9): RemoteArmorRepairModule.cs, RemoteArmorRepairModule.cs, Perpetuum.Modules, OnAction(), if(), OnRepair(), AcceptVisitor(), OnError() (+1 more)

### Community 572 - "Entity (Community 572)"
Cohesion: 0.42
Nodes (9): LoggersModule.cs, LoggersModule.cs, ChannelLogger(), LoggerCache(), LoggersModule, return(), Perpetuum.Bootstrapper.Modules, Load() (+1 more)

### Community 571 - "Entity (Community 571)"
Cohesion: 0.42
Nodes (9): ZoneSmooth.cs, ZoneSmooth.cs, return(), Perpetuum.RequestHandlers.Zone, ZoneSmooth, if(), CalculateBufferOffset(), HandleRequest() (+1 more)

### Community 518 - "Entity (Community 518)"
Cohesion: 0.22
Nodes (9): AuraEffect.cs, ToString(), OnTick(), EffectTargetSelector(), AuraEffect, foreach(), GetTargets(), OnRemoved() (+1 more)

### Community 523 - "Entity (Community 523)"
Cohesion: 0.22
Nodes (9): FieldEccmEffectGenerator.cs, foreach(), ApplyEffect(), CheckDeploymentAndThrow(), Perpetuum.Zones.FieldEffectGenerators, SetDespawnTime(), OnUpdate(), GetTargetUnits() (+1 more)

### Community 526 - "Entity (Community 526)"
Cohesion: 0.42
Nodes (9): IPAddressesProvider.cs, IPAddressesProvider.cs, DnsAddresses(), GatewayAddresses(), ipExtractor(), UnicastAddresses(), IPAddressesProvider, Open.Nat.Utils (+1 more)

### Community 525 - "Entity (Community 525)"
Cohesion: 0.42
Nodes (9): EconomySinkEffectivenessViewModel.cs, EconomySinkEffectivenessViewModel.cs, RefreshAsync(), CanRefresh(), foreach(), catch(), OnIsLoadingChanged(), Perpetuum.AdminTool.ViewModels (+1 more)

### Community 560 - "Entity (Community 560)"
Cohesion: 0.42
Nodes (9): EffectToken.cs, EffectToken.cs, ToString(), Perpetuum.Zones.Effects, Equals(), NewToken(), if(), EffectToken() (+1 more)

### Community 563 - "Entity (Community 563)"
Cohesion: 0.42
Nodes (9): ArtifactScanner.cs, ArtifactScanner.cs, Scan(), foreach(), Perpetuum.Zones.Artifacts.Scanners, if(), ArtifactScanner(), CreateLoots() (+1 more)

### Community 564 - "Entity (Community 564)"
Cohesion: 0.22
Nodes (9): ItemShop.cs, GetEntry(), Buy(), foreach(), EntriesToDictionary(), CreateItemShopEntryFromRecord(), ItemShopEntry(), Perpetuum.Services.ItemShop (+1 more)

### Community 567 - "Entity (Community 567)"
Cohesion: 0.22
Nodes (9): MissionFilter.cs, IsMissionRunningWithThisCategoryAndLevel(), GetConfigMissionsByCategoryAndLevel(), IsMissionRunningWithThisCategory(), IsConfigMissionAvailable(), IsCollectorAvailable(), CheckTutorialMissions(), Perpetuum.Services.MissionEngine (+1 more)

### Community 569 - "Entity (Community 569)"
Cohesion: 0.22
Nodes (9): Robot.Properties.cs, CalculateValue(), AddProperty(), foreach(), DecayChanceProperty(), SimulateFitting(), if(), PowerGridProperty() (+1 more)

### Community 568 - "Entity (Community 568)"
Cohesion: 0.22
Nodes (9): MathHelper.cs, TensionedEaseInEaseOut(), ReverseTensionedEaseInEaseOut(), Vector2(), DistanceFromLineSegment(), DirectionTo(), DistanceFalloff(), DirectionToVector() (+1 more)

### Community 546 - "Entity (Community 546)"
Cohesion: 0.42
Nodes (9): ZonePBSFixOrphaned.cs, ZonePBSFixOrphaned.cs, Perpetuum.RequestHandlers.Zone, catch(), if(), HandleRequest(), foreach(), ZonePBSFixOrphaned (+1 more)

### Community 620 - "Entity (Community 620)"
Cohesion: 0.22
Nodes (9): GoodiePackHandler.cs, RedeemDone(), foreach(), RedeemableItemInfo(), GoodiePackHandler(), Redeem(), if(), for() (+1 more)

### Community 554 - "Entity (Community 554)"
Cohesion: 0.22
Nodes (9): RemoteCommand.cs, ModifyDroneArmorMax(), AcceptVisitor(), Initialize(), Perpetuum.Items.Ammos, ModifyDroneRemoteRepairAmount(), ModifyDroneMiningAmount(), ModifyDroneDamage() (+1 more)

### Community 553 - "Entity (Community 553)"
Cohesion: 0.42
Nodes (9): IdleAI.cs, IdleAI.cs, ToHomeAI(), Update(), ToAggressorAI(), if(), Perpetuum.Zones.NpcSystem.AI, IdleAI() (+1 more)

### Community 552 - "Entity (Community 552)"
Cohesion: 0.42
Nodes (9): PlayerDeathLogger.cs, PlayerDeathLogger.cs, WriteLogEventToDb(), if(), PlayerDeathLogger(), Perpetuum.Players, NpcDeathLogEvent, Write() (+1 more)

### Community 549 - "Entity (Community 549)"
Cohesion: 0.22
Nodes (9): LandMine.cs, Perpetuum.Zones.LandMines, GetNoticedUnits(), OnUpdate(), OnUnitsFound(), LandMine, IsInRangeOf3D(), UpdateUnitVisibility() (+1 more)

### Community 547 - "Entity (Community 547)"
Cohesion: 0.22
Nodes (9): PmpNatDevice.cs, if(), DeletePortMapAsync(), CreatePortMapListen(), CreatePortMapAsync(), MappingException(), InternalCreatePortMapAsync(), while() (+1 more)

### Community 559 - "Entity (Community 559)"
Cohesion: 0.22
Nodes (9): ProductionEnablerNodes.cs, PBSResearchLabEnablerNode, PBSMillEnablerNode, PBSPrototyperEnablerNode, PBSRefineryEnablerNode, PBSReprocessEnablerNode, PBSRepairEnablerNode, Perpetuum.Zones.PBS.ProductionNodes (+1 more)

### Community 521 - "Entity (Community 521)"
Cohesion: 0.42
Nodes (9): SparkTeleportUse.cs, SparkTeleportUse.cs, PerpetuumException(), CheckExtensionLevelAndThrowIfFailed(), Perpetuum.RequestHandlers.Sparks, HandleRequest(), if(), using() (+1 more)

### Community 517 - "Entity (Community 517)"
Cohesion: 0.42
Nodes (9): FlockChanges.cs, FlockChanges.cs, Perpetuum.AdminTool.Editing, ComputeBulkChanges(), BuildDelete(), if(), foreach(), BuildInsert() (+1 more)

### Community 516 - "Entity (Community 516)"
Cohesion: 0.22
Nodes (9): MarketAutoOrdersManager.cs, Start(), Update(), RecalculatePricesAndRenewOrdersAsync(), Stop(), ConsolidateStatisticsAsync(), ConsolidateStatistics(), Perpetuum.Services.MarketEngine (+1 more)

### Community 528 - "Entity (Community 528)"
Cohesion: 0.22
Nodes (9): CoveringAI.cs, UpdateMovement(), foreach(), BuildPath(), if(), CoveringAI(), PruneInactiveHostiles(), WriteLog() (+1 more)

### Community 540 - "Entity (Community 540)"
Cohesion: 0.22
Nodes (9): ContentInvariantTests.cs, Perpetuum.Tests.Integration.Content, The_shape_these_invariants_use_really_does_detect_a_dangling_reference(), Invariant(), if(), Every_documented_content_invariant_holds(), ContentInvariantTests, foreach() (+1 more)

### Community 541 - "Entity (Community 541)"
Cohesion: 0.42
Nodes (9): LookupCache.cs, LookupCache.cs, while(), RefreshEntitiesAsync(), RefreshAllAsync(), RefreshTemplatesAsync(), LookupCache, Perpetuum.AdminTool.Common (+1 more)

### Community 539 - "Entity (Community 539)"
Cohesion: 0.42
Nodes (9): TemplateRelationChanges.cs, TemplateRelationChanges.cs, foreach(), BuildDelete(), ComputeBulkChanges(), BuildInsert(), RawSqlChange(), Perpetuum.AdminTool.Editing (+1 more)

### Community 532 - "Entity (Community 532)"
Cohesion: 0.22
Nodes (9): EntityDetailViewModel.cs, Save(), Perpetuum.AdminTool.ViewModels, AddStat(), Discard(), OnRowChanged(), EntityDetailViewModel(), EnqueueDelete() (+1 more)

### Community 533 - "Entity (Community 533)"
Cohesion: 0.42
Nodes (9): RobotTemplateRelations.cs, RobotTemplateRelations.cs, CreateRobotTemplateRelationFromRecord(), foreach(), GetAll(), RobotTemplateRelations(), Init(), Perpetuum.Items.Templates (+1 more)

### Community 601 - "Entity (Community 601)"
Cohesion: 0.42
Nodes (9): EventProcessor.cs, EventProcessor.cs, HandleMessage(), NotImplementedException(), OnError(), Perpetuum.Services.EventServices.EventProcessors, OnNext(), OnCompleted() (+1 more)

### Community 600 - "Entity (Community 600)"
Cohesion: 0.42
Nodes (9): AsyncProcess.cs, AsyncProcess.cs, Stop(), Update(), while(), if(), catch(), AsyncProcess() (+1 more)

### Community 603 - "Entity (Community 603)"
Cohesion: 0.42
Nodes (9): PBSRegisterHelper.cs, PBSRegisterHelper.cs, Perpetuum.Zones.ProximityProbes, WriteRegistersToDb(), PBSRegGetEidsByRegisteredCharacter(), DeleteRegisteredMembers(), ClearMembersFromSql(), GetRegisteredMembers() (+1 more)

### Community 597 - "Entity (Community 597)"
Cohesion: 0.42
Nodes (9): ContainerMover.cs, ContainerMover.cs, foreach(), Perpetuum.RequestHandlers, HandleRequest(), using(), if(), ContainerFinder() (+1 more)

### Community 611 - "Entity (Community 611)"
Cohesion: 0.22
Nodes (9): SeasonsViewModel.cs, ShowSeasons(), OnIsInDetailChanged(), Perpetuum.AdminTool.ViewModels, SeasonsViewModel(), OnShowPackagesChanged(), if(), BackToList() (+1 more)

### Community 596 - "Entity (Community 596)"
Cohesion: 0.42
Nodes (9): SapAttackerPresence.cs, SapAttackerPresence.cs, Perpetuum.Zones.NpcSystem.SapAttackers, IsActivePresence(), DeactivatePresence(), SapAttackerPresence(), SetActivePresence(), ReferenceEquals() (+1 more)

### Community 606 - "Entity (Community 606)"
Cohesion: 0.42
Nodes (9): MarketAddCategory.cs, MarketAddCategory.cs, switch(), using(), foreach(), MarketAddCategory(), HandleRequest(), if() (+1 more)

### Community 524 - "Entity (Community 524)"
Cohesion: 0.42
Nodes (9): RareMaterialHandler.cs, RareMaterialHandler.cs, RareMaterialHandler(), GenerateRareMaterials(), CreateFromDbDataRecord(), Perpetuum.Zones.Terrains.Materials, if(), foreach() (+1 more)

### Community 515 - "Entity (Community 515)"
Cohesion: 0.22
Nodes (9): Creature.cs, UpdateUnitVisibility(), UpdatePlayerVisibility(), switch(), OnUnitEffectChanged(), SelectOptimalLockTargetFor(), OnUnitLockStateChanged(), Perpetuum.Zones.NpcSystem (+1 more)

### Community 548 - "Entity (Community 548)"
Cohesion: 0.42
Nodes (9): CharacterWallet.cs, CharacterWallet.cs, Perpetuum.Accounting.Characters, OnBalanceUpdating(), switch(), OnCommited(), SetBalance(), CharacterWallet() (+1 more)

### Community 612 - "Entity (Community 612)"
Cohesion: 0.42
Nodes (9): SimpleSwitch.cs, SimpleSwitch.cs, SimpleSwitch, CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, if(), CanUseAndCheckError(), AcceptVisitor() (+1 more)

### Community 529 - "Entity (Community 529)"
Cohesion: 0.42
Nodes (9): ZoneExtensions.Bitmap.cs, ZoneExtensions.Bitmap.cs, CreatePassableBitmap(), Bitmap(), CreateBitmap(), SaveBitmap(), SaveBitmapHelper(), Perpetuum.Zones (+1 more)

### Community 537 - "Entity (Community 537)"
Cohesion: 0.22
Nodes (9): ExtensionReader.cs, GetAllMajorExtensions(), foreach(), GetAllCorporationExtensions(), GetRobotComponentExtensionBonus(), GetExtensions(), GetAllSparkExtensions(), Perpetuum.Services.ExtensionService (+1 more)

### Community 534 - "Entity (Community 534)"
Cohesion: 0.42
Nodes (9): CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository.cs, CachedCharacterProfileRepository(), NotImplementedException(), GetAll(), Remove(), GetAllByAccount(), Perpetuum.Accounting.Characters (+1 more)

### Community 602 - "Entity (Community 602)"
Cohesion: 0.22
Nodes (9): TransportAssignment.Helpers.cs, SendCommandWithTransportAssignmentsAndContainer(), AdministerDelivery(), PrepareDeliverOneAssignment(), foreach(), catch(), if(), using() (+1 more)

### Community 619 - "Entity (Community 619)"
Cohesion: 0.42
Nodes (9): PBSCoreTransmitter.cs, PBSCoreTransmitter.cs, ToDictionary(), PBSActiveObjectAction(), GetDebugInfo(), if(), Perpetuum.Zones.PBS.CoreTransmitters, AcceptVisitor() (+1 more)

### Community 605 - "Entity (Community 605)"
Cohesion: 0.42
Nodes (9): ArtifactInfo.cs, ArtifactInfo.cs, Perpetuum.Zones.Artifacts, ArtifactInfo(), if(), DynamicArtifactInfo(), GenerateArtifactInfo(), NonPersistentArtifactInfo() (+1 more)

### Community 610 - "Entity (Community 610)"
Cohesion: 0.42
Nodes (9): IRelicManager.cs, IRelicManager.cs, Start(), Stop(), Perpetuum.Services.Relics, Update(), GetRelicListDictionary(), ForceSpawnRelicAt() (+1 more)

### Community 514 - "Entity (Community 514)"
Cohesion: 0.42
Nodes (9): CombatSummary.cs, CombatSummary.cs, ToDictionary(), Factory(), switch(), Perpetuum.Zones.CombatLogs, HandleCombatEvent(), if() (+1 more)

### Community 509 - "Entity (Community 509)"
Cohesion: 0.22
Nodes (9): Lock.cs, Cancel(), AcceptVisitor(), Start(), Update(), switch(), Perpetuum.Zones.Locking.Locks, LockEventHandler() (+1 more)

### Community 695 - "Entity (Community 695)"
Cohesion: 0.46
Nodes (8): PlayerExtensions.cs, PlayerExtensions.cs, SendStartProgressBar(), foreach(), Perpetuum.Players.ExtensionMethods, SendPacket(), SendEndProgressBar(), ToCharacters()

### Community 694 - "Entity (Community 694)"
Cohesion: 0.46
Nodes (8): OptimalRangeProperty.cs, OptimalRangeProperty.cs, Perpetuum.Modules.ModuleProperties, if(), AddEffectModifier(), ApplyEffectModifiers(), CalculateValue(), OptimalRangeProperty()

### Community 697 - "Entity (Community 697)"
Cohesion: 0.46
Nodes (8): MarketTaxChangeLogger.cs, MarketTaxChangeLogger.cs, GetHistory(), Format(), Log(), LogEventFormatter(), Perpetuum.Services.MarketEngine, MarketTaxChangeLogger()

### Community 696 - "Entity (Community 696)"
Cohesion: 0.46
Nodes (8): CachedReadOnlyRepository.cs, CachedReadOnlyRepository.cs, Get(), GetAll(), CachedReadOnlyRepository(), Perpetuum, NotImplementedException(), Remove()

### Community 698 - "Entity (Community 698)"
Cohesion: 0.46
Nodes (8): MarketRobotPriceWriter.cs, MarketRobotPriceWriter.cs, Perpetuum.Services.MarketEngine, if(), foreach(), MarketRobotPriceWriter(), WriteRobotPrices(), Update()

### Community 704 - "Entity (Community 704)"
Cohesion: 0.46
Nodes (8): InsuranceDescription.cs, InsuranceDescription.cs, PayOut(), InsuranceDescription, InsurancePayOut(), if(), Perpetuum.Services.Insurance, ToString()

### Community 703 - "Entity (Community 703)"
Cohesion: 0.46
Nodes (8): MineralScanResult.cs, MineralScanResult.cs, ToString(), ToPacket(), MineralScanResult(), ToItem(), ToDictionary(), Perpetuum.Zones.Scanning.Results

### Community 707 - "Entity (Community 707)"
Cohesion: 0.46
Nodes (8): GameTimeInfo.cs, GameTimeInfo.cs, FromTime(), FromCurrentTime(), GameTimeInfo(), GetDayState(), Perpetuum.Services.Daytime, if()

### Community 706 - "Entity (Community 706)"
Cohesion: 0.25
Nodes (8): MissionHandler.cs, SignalParticipationAsync(), MissionHandler(), foreach(), if(), CollectTargetsFromAllGangMembers(), EnqueueMissionEventInfo(), EnqueueMissionEventInfoLocally()

### Community 708 - "Entity (Community 708)"
Cohesion: 0.46
Nodes (8): IExtensionReader.cs, IExtensionReader.cs, GetRobotComponentExtensionBonus(), GetExtensions(), GetEnablerExtensions(), GetCharacterDefaultExtensions(), IExtensionReader, Perpetuum.Services.ExtensionService

### Community 713 - "Entity (Community 713)"
Cohesion: 0.25
Nodes (8): SessionManager.cs, SessionManager(), if(), GetByCharacter(), OnSessionAdded(), Add(), GetByAccount(), Stop()

### Community 714 - "Entity (Community 714)"
Cohesion: 0.46
Nodes (8): Scanner.Artifact.cs, Scanner.Artifact.cs, Perpetuum.Zones.Scanning.Scanners, BuildScanArtifactResultPacket(), foreach(), CreateArtifactScanner(), Visit(), using()

### Community 680 - "Entity (Community 680)"
Cohesion: 0.46
Nodes (8): CategoryFlagsCatalog.cs, CategoryFlagsCatalog.cs, if(), CategoryFlagsCatalog(), Describe(), Entry(), foreach(), Perpetuum.AdminTool.Entities

### Community 679 - "Entity (Community 679)"
Cohesion: 0.46
Nodes (8): RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow.xaml.cs, RobotTemplateEditorWindow(), OnOkClick(), InitializeComponent(), if(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 670 - "Entity (Community 670)"
Cohesion: 0.46
Nodes (8): ZonePlaceWall.cs, ZonePlaceWall.cs, using(), for(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZonePlaceWall

### Community 669 - "Entity (Community 669)"
Cohesion: 0.46
Nodes (8): LoginViewModel.cs, LoginViewModel.cs, switch(), OpenSettings(), Cancel(), LoginAsync(), LoginViewModel(), Perpetuum.AdminTool.ViewModels

### Community 671 - "Entity (Community 671)"
Cohesion: 0.46
Nodes (8): ItemShopBuy.cs, ItemShopBuy.cs, if(), Perpetuum.RequestHandlers, ItemShopBuy, PerpetuumException(), HandleRequest(), using()

### Community 673 - "Entity (Community 673)"
Cohesion: 0.46
Nodes (8): EntityRepositoryExtensions.cs, EntityRepositoryExtensions.cs, LoadOrThrow(), ForceUpdate(), DeleteTreeButNotRoot(), DeleteTree(), foreach(), Perpetuum.EntityFramework

### Community 672 - "Entity (Community 672)"
Cohesion: 0.46
Nodes (8): ZoneDecorDelete.cs, ZoneDecorDelete.cs, ZoneDecorDelete, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if(), PerpetuumException()

### Community 675 - "Entity (Community 675)"
Cohesion: 0.46
Nodes (8): PriorityQueue.cs, PriorityQueue.cs, Perpetuum.Collections, Enqueue(), if(), while(), PriorityQueue(), TryDequeue()

### Community 674 - "Entity (Community 674)"
Cohesion: 0.46
Nodes (8): ReturnCorporationOwnderItems.cs, ReturnCorporationOwnderItems.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), if(), foreach(), ReturnCorporationOwnderItems()

### Community 677 - "Entity (Community 677)"
Cohesion: 0.25
Nodes (8): EconomyNicFlowViewModel.cs, var(), RefreshAsync(), CanRefresh(), catch(), EconomyNicFlowViewModel(), Perpetuum.AdminTool.ViewModels, TotalIn()

### Community 676 - "Entity (Community 676)"
Cohesion: 0.46
Nodes (8): BlurTerraformingOperation.cs, BlurTerraformingOperation.cs, AcceptVisitor(), BlurTerraformingOperation(), Perpetuum.Zones.Terrains.Terraforming.Operations, if(), foreach(), ProduceDirection()

### Community 678 - "Entity (Community 678)"
Cohesion: 0.46
Nodes (8): ExtensionRevert.cs, ExtensionRevert.cs, Perpetuum.RequestHandlers.Extensions, ExtensionRevert, foreach(), HandleRequest(), if(), using()

### Community 681 - "Entity (Community 681)"
Cohesion: 0.25
Nodes (8): Turret.cs, OnUnitTileChanged(), AcceptVisitor(), AddLock(), OnUnitEffectChanged(), OnEnterZone(), Perpetuum.Zones.NpcSystem, OnUpdate()

### Community 690 - "Entity (Community 690)"
Cohesion: 0.25
Nodes (8): PackageItemPickItem.cs, Perpetuum.AdminTool.Packages, CategoryFlagsMask(), MatchesAnyRoot(), GetTierLabel(), BuildFilteredList(), while(), return()

### Community 689 - "Entity (Community 689)"
Cohesion: 0.25
Nodes (8): ResearchPanelViewModel.cs, var(), LoadFromClone(), AddEnablerExtension(), Initialize(), AddResearchCost(), AddTechTreeRow(), Perpetuum.AdminTool.NewItem

### Community 837 - "Entity (Community 837)"
Cohesion: 0.25
Nodes (8): ResearchLab.cs, PerpetuumException(), CalculateMaterialAndTimeEfficiency(), EndResearch(), LoadItemAndResearchKit(), if(), CalculateFinalResearchTimeSeconds(), return()

### Community 836 - "Entity (Community 836)"
Cohesion: 0.25
Nodes (8): MissionSwitch.cs, Use(), Perpetuum.Services.MissionEngine.MissionStructures, GetUseResult(), CheckErrorAndOmitSwitchActive(), CreateInteractionBeam(), CanUseAndCheckError(), MissionSwitch()

### Community 745 - "Entity (Community 745)"
Cohesion: 0.46
Nodes (8): EnergyDispersionModule.cs, EnergyDispersionModule.cs, Perpetuum.Modules, ModifyValueByReactorRadiation(), EnergyDispersionEventArgs(), AddProperty(), EnergyDispersionModule(), if()

### Community 744 - "Entity (Community 744)"
Cohesion: 0.46
Nodes (8): PlantRuleLoader.cs, PlantRuleLoader.cs, PlantRuleLoader(), LoadRuleByName(), if(), LoadPlantRulesWithOverrides(), foreach(), Perpetuum.Zones.Terrains.Materials.Plants

### Community 844 - "Entity (Community 844)"
Cohesion: 0.25
Nodes (8): TeleportUse.cs, TeleportUse(), switch(), if(), TeleportPlayerValidator(), VisitMobileTeleport(), VisitTeleport(), ValidatePlayer()

### Community 843 - "Entity (Community 843)"
Cohesion: 0.46
Nodes (8): ChannelMember.cs, ChannelMember.cs, WithRole(), ToString(), Perpetuum.Services.Channels, HasRole(), ChannelMember(), ToDictionary()

### Community 749 - "Entity (Community 749)"
Cohesion: 0.25
Nodes (8): AdaptiveAlloyModule.cs, SetupEffect(), switch(), Perpetuum.Modules.AdaptiveAlloy, RegisterDamage(), SetRenewRequired(), Unequip(), while()

### Community 748 - "Entity (Community 748)"
Cohesion: 0.46
Nodes (8): MineDetectorModule.cs, MineDetectorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if(), MineDetectorModule(), AcceptVisitor(), AddProperty()

### Community 752 - "Entity (Community 752)"
Cohesion: 0.46
Nodes (8): EquipmentSetBonusCalculator.cs, EquipmentSetBonusCalculator.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusCalculator(), Compute(), foreach(), EquipmentSetBonusResult(), if()

### Community 751 - "Entity (Community 751)"
Cohesion: 0.25
Nodes (8): PassiveHackingSAP.cs, RemovePlayerInfo(), OnUpdate(), AppendTopScoresToPacket(), IncrementPlayerScore(), GetPlayersInSAPRange(), AppendPlayerTopScoresToPacket(), Perpetuum.Zones.Intrusion

### Community 746 - "Entity (Community 746)"
Cohesion: 0.46
Nodes (8): TargetPainterModule.cs, TargetPainterModule.cs, Perpetuum.Modules.EffectModules, if(), AcceptVisitor(), AddProperty(), SetupEffect(), TargetPainterModule()

### Community 759 - "Entity (Community 759)"
Cohesion: 0.25
Nodes (8): VolunteerCEOService.cs, catch(), TakeOverCeoRole(), ClearVolunteer(), AddVolunteer(), GetVolunteer(), Perpetuum.Groups.Corporations, using()

### Community 763 - "Entity (Community 763)"
Cohesion: 0.25
Nodes (8): ZoneEnterQueueService.cs, SendReplyCommand(), lock(), LoadPlayerAndSendReply(), if(), OnQueueChanged(), ZoneEnterQueueService(), while()

### Community 762 - "Entity (Community 762)"
Cohesion: 0.25
Nodes (8): Mapping.cs, ToString(), switch(), Equals(), ShoundRenew(), Open.Nat, IsExpired(), GetHashCode()

### Community 764 - "Entity (Community 764)"
Cohesion: 0.46
Nodes (8): NpcsModule.cs, NpcsModule.cs, Perpetuum.Bootstrapper.Modules, NpcsModule, if(), Load(), switch(), return()

### Community 767 - "Entity (Community 767)"
Cohesion: 0.46
Nodes (8): UnitProperty.cs, UnitProperty.cs, CalculateValue(), IsRelated(), foreach(), if(), UnitProperty(), Perpetuum.Units

### Community 766 - "Entity (Community 766)"
Cohesion: 0.46
Nodes (8): TcpListenerExtensions.cs, TcpListenerExtensions.cs, Start(), AcceptSocketCallback(), Perpetuum.Network, ListenerHelper(), catch(), if()

### Community 758 - "Entity (Community 758)"
Cohesion: 0.25
Nodes (8): VolunteerCEORepository.cs, NotImplementedException(), Delete(), Insert(), CreateVolunteerCEOFromRecord(), Get(), Update(), Perpetuum.Groups.Corporations

### Community 757 - "Entity (Community 757)"
Cohesion: 0.46
Nodes (8): RobotTemplateRelationRow.cs, RobotTemplateRelationRow.cs, RobotTemplateRelationSnapshot, RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Templates, ApplySnapshot(), CreateNew(), RobotTemplateRelationRow()

### Community 743 - "Entity (Community 743)"
Cohesion: 0.46
Nodes (8): RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule.cs, RemoteControlledHarvesterModule(), DoHarvesting(), if(), OnAction(), AcceptVisitor(), Perpetuum.Modules

### Community 742 - "Entity (Community 742)"
Cohesion: 0.25
Nodes (8): Damage.cs, WithSourcePosition(), WithFalloff(), WithExplosionRadius(), WithDamage(), WithAttacker(), if(), WithOptimalRange()

### Community 666 - "Entity (Community 666)"
Cohesion: 0.46
Nodes (8): Command.cs, Command.cs, ToString(), if(), foreach(), CheckArguments(), Command(), Perpetuum

### Community 665 - "Entity (Community 665)"
Cohesion: 0.46
Nodes (8): GangKick.cs, GangKick.cs, using(), Perpetuum.RequestHandlers.Gangs, HandleRequest(), GangKick(), if(), PerpetuumException()

### Community 725 - "Entity (Community 725)"
Cohesion: 0.46
Nodes (8): Vector2Extensions.cs, Vector2Extensions.cs, if(), GetAngle(), IsInRange(), for(), LineTo(), Perpetuum

### Community 726 - "Entity (Community 726)"
Cohesion: 0.25
Nodes (8): MissionSpotObjects.cs, foreach(), MissionSpot(), GenerateMissionSpotsFromPositions(), GetRandomPointSpotsFromTargets(), if(), GetTerminalPositionsFromZone(), MissionSpotStat()

### Community 727 - "Entity (Community 727)"
Cohesion: 0.25
Nodes (8): MissionTargetRewardCalculator.cs, MissionTargetRewardCalculator(), if(), Log(), PayAsArtifact(), PayQuantityAndReward(), PayAsMineral(), PayReward()

### Community 728 - "Entity (Community 728)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemWindow.xaml.cs, AddAutoMarketItemWindow.xaml.cs, Perpetuum.AdminTool.Views, AddAutoMarketItemWindow(), OnCancelClick(), OnAddClick(), InitializeComponent(), if()

### Community 733 - "Entity (Community 733)"
Cohesion: 0.25
Nodes (8): Effect.cs, Perpetuum.Zones.Effects, ApplyTo(), AppendToStream(), OnTick(), EffectFactory(), EffectEventHandler(), Update()

### Community 732 - "Entity (Community 732)"
Cohesion: 0.25
Nodes (8): DecorDescription.cs, ToDictionary(), DecorDescription, FindQuaternionRotation(), Perpetuum.Zones.Decors, GetHomogeneousPosition(), FindQuaternionRotationAndMirror(), GetServerPosition()

### Community 734 - "Entity (Community 734)"
Cohesion: 0.25
Nodes (8): AccountCreditHandler.cs, Update(), foreach(), catch(), Stop(), Start(), Perpetuum.Accounting, using()

### Community 736 - "Entity (Community 736)"
Cohesion: 0.25
Nodes (8): ItemSupply.cs, OnPeriodOver(), catch(), AcceptVisitor(), CreateInteractionBeam(), CreateSuccessBeam(), Perpetuum.Services.MissionEngine.MissionStructures, using()

### Community 735 - "Entity (Community 735)"
Cohesion: 0.46
Nodes (8): CharacterCleaner.cs, CharacterCleaner.cs, ProductionAbort(), Perpetuum.Accounting.Characters, if(), CleanUp(), MissionForceAbort(), CharacterCleaner()

### Community 739 - "Entity (Community 739)"
Cohesion: 0.25
Nodes (8): RobotTemplateRelationsView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnAddClick(), OnSaveClick(), OnReloadClick(), while(), RobotTemplateRelationsView()

### Community 738 - "Entity (Community 738)"
Cohesion: 0.46
Nodes (8): AddFlockRowWindow.xaml.cs, AddFlockRowWindow.xaml.cs, OnCancelClick(), foreach(), InitializeComponent(), OnAddClick(), AddFlockRowWindow(), Perpetuum.AdminTool.Views

### Community 741 - "Entity (Community 741)"
Cohesion: 0.46
Nodes (8): ISafeSpawnPointsRepository.cs, ISafeSpawnPointsRepository.cs, Delete(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints, GetAll(), Add(), ISafeSpawnPointsRepository, Update()

### Community 624 - "Entity (Community 624)"
Cohesion: 0.46
Nodes (8): AddSetMemberWindow.xaml.cs, AddSetMemberWindow.xaml.cs, InitializeComponent(), OnAddClick(), AddSetMemberWindow(), if(), OnCancelClick(), Perpetuum.AdminTool.Views

### Community 623 - "Entity (Community 623)"
Cohesion: 0.46
Nodes (8): TeleportDescription.cs, TeleportDescription.cs, ToDictionary(), if(), Perpetuum.Zones.Teleporting, GetRandomTargetPosition(), IsValid(), TeleportDescription

### Community 627 - "Entity (Community 627)"
Cohesion: 0.25
Nodes (8): AutoMarketTradeListViewModel.cs, Remove(), Perpetuum.AdminTool.ViewModels, AutoMarketTradeListViewModel(), AddItem(), QueueSave(), LoadAsync(), catch()

### Community 626 - "Entity (Community 626)"
Cohesion: 0.25
Nodes (8): AutoMarketRawMaterialsViewModel.cs, foreach(), OnIsLoadingChanged(), CanRefresh(), Perpetuum.AdminTool.ViewModels, catch(), AutoMarketRawMaterialsViewModel(), RefreshAsync()

### Community 847 - "Entity (Community 847)"
Cohesion: 0.46
Nodes (8): ZonePutPlant.cs, ZonePutPlant.cs, ZonePutPlant, HandleRequest(), using(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 622 - "Entity (Community 622)"
Cohesion: 0.46
Nodes (8): FakeResultSet.cs, FakeResultSet.cs, ArgumentException(), if(), Empty(), foreach(), FromRows(), Perpetuum.Tests.Fakes.Data

### Community 841 - "Entity (Community 841)"
Cohesion: 0.46
Nodes (8): SAPRelic.cs, SAPRelic.cs, Perpetuum.Services.Relics, SetOutpost(), SAPRelic, PopRelic(), if(), BuildAndAddToZone()

### Community 842 - "Entity (Community 842)"
Cohesion: 0.46
Nodes (8): ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel.cs, ConnectionSettingsViewModel(), BuildSnapshot(), var(), TestAsync(), Save(), Perpetuum.AdminTool.ViewModels

### Community 625 - "Entity (Community 625)"
Cohesion: 0.46
Nodes (8): GangSetLeader.cs, GangSetLeader.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, GangSetLeader(), HandleRequest(), if()

### Community 629 - "Entity (Community 629)"
Cohesion: 0.25
Nodes (8): NormalFlock.cs, OnMemberDead(), ToDictionary(), Perpetuum.Zones.NpcSystem.Flocks, GetRespawnTime(), GetNextSpawnTime(), Update(), ToString()

### Community 628 - "Entity (Community 628)"
Cohesion: 0.46
Nodes (8): AddSetThresholdViewModel.cs, AddSetThresholdViewModel.cs, if(), OnFilterTextChanged(), MatchesFilter(), foreach(), AddSetThresholdViewModel(), Perpetuum.AdminTool.ViewModels

### Community 631 - "Entity (Community 631)"
Cohesion: 0.46
Nodes (8): CorporationVolunteerForCeo.cs, CorporationVolunteerForCeo.cs, using(), CorporationVolunteerForCeo(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations, PerpetuumException()

### Community 630 - "Entity (Community 630)"
Cohesion: 0.46
Nodes (8): CorporationRentHangar.cs, CorporationRentHangar.cs, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), CorporationRentHangar(), using()

### Community 652 - "Entity (Community 652)"
Cohesion: 0.46
Nodes (8): ArtifactReader.cs, ArtifactReader.cs, if(), CreateArtifactFromRecord(), GetArtifactInfo(), GetArtifactLoots(), GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories

### Community 651 - "Entity (Community 651)"
Cohesion: 0.46
Nodes (8): PresenceRepository.cs, PresenceRepository.cs, while(), PresenceLoad, Perpetuum.AdminTool.Npc, LoadZoneSpawnPicksAsync(), LoadAllAsync(), PresenceRepository()

### Community 656 - "Entity (Community 656)"
Cohesion: 0.46
Nodes (8): ValueTypeExtensionsTests.cs, ValueTypeExtensionsTests.cs, Perpetuum.Tests.Unit, Clamp_int_bounds_the_value(), Max_returns_the_higher_of_the_two(), Min_returns_the_lower_of_the_two(), ValueTypeExtensionsTests, ToBool_is_true_only_above_zero()

### Community 655 - "Entity (Community 655)"
Cohesion: 0.46
Nodes (8): LotteryItem.cs, LotteryItem.cs, WeightInfo(), Perpetuum.Items, AcceptVisitor(), LotteryItem(), if(), PickRandomItem()

### Community 662 - "Entity (Community 662)"
Cohesion: 0.46
Nodes (8): AccessLevelExtensions.cs, AccessLevelExtensions.cs, return(), IsAdminOrGm(), Perpetuum, IsAnyPrivilegeSet(), IsAny(), switch()

### Community 661 - "Entity (Community 661)"
Cohesion: 0.25
Nodes (8): ValueTypeExtensions.cs, return(), IsZero(), IsApproximatelyEqual(), Clamp(), IsInRange(), if(), Mix()

### Community 636 - "Entity (Community 636)"
Cohesion: 0.46
Nodes (8): CorporationVoteCast.cs, CorporationVoteCast.cs, using(), HandleRequest(), PerpetuumException(), if(), CorporationVoteCast, Perpetuum.RequestHandlers.Corporations

### Community 639 - "Entity (Community 639)"
Cohesion: 0.46
Nodes (8): MineralScanResultMove.cs, MineralScanResultMove.cs, foreach(), HandleRequest(), MineralScanResultMove, if(), using(), Perpetuum.RequestHandlers

### Community 638 - "Entity (Community 638)"
Cohesion: 0.46
Nodes (8): RobotTemplateAdd.cs, RobotTemplateAdd.cs, using(), RobotTemplateAdd(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates, if(), SendRobotTemplateListWhenTransactionCompleted()

### Community 646 - "Entity (Community 646)"
Cohesion: 0.46
Nodes (8): IPseudoThreatManager.cs, IPseudoThreatManager.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, IPseudoThreatManager, AwardPseudoThreats(), AddOrRefreshExisting(), Update(), Remove()

### Community 645 - "Entity (Community 645)"
Cohesion: 0.46
Nodes (8): ChatLogger.cs, ChatLogger.cs, LogMessage(), ChatLogFormatter, ChatLogEvent(), ChatLoggerFactory(), Format(), Perpetuum.Common.Loggers

### Community 634 - "Entity (Community 634)"
Cohesion: 0.25
Nodes (8): Npc.cs, IsWalkable(), if(), IsHostile(), SetEP(), EnqueueKill(), Npc(), SearchForMissionOwnerAndSubmitKill()

### Community 633 - "Entity (Community 633)"
Cohesion: 0.46
Nodes (8): RobotTemplateReader.cs, RobotTemplateReader.cs, RobotTemplateReader, if(), CreateRobotTemplateFromRecord(), GetAll(), Get(), Perpetuum.Items.Templates

### Community 664 - "Entity (Community 664)"
Cohesion: 0.46
Nodes (8): RemoteControlledDrillerModule.cs, RemoteControlledDrillerModule.cs, OnAction(), if(), AcceptVisitor(), DoExtractMinerals(), RemoteControlledDrillerModule(), Perpetuum.Modules

### Community 663 - "Entity (Community 663)"
Cohesion: 0.46
Nodes (8): GangDelete.cs, GangDelete.cs, using(), Perpetuum.RequestHandlers.Gangs, GangDelete(), if(), HandleRequest(), PerpetuumException()

### Community 650 - "Entity (Community 650)"
Cohesion: 0.46
Nodes (8): EconomyInsuranceRepository.cs, EconomyInsuranceRepository.cs, Perpetuum.AdminTool.Economy, RecalculateAsync(), LoadPricesAsync(), LoadConfigAsync(), EconomyInsuranceRepository(), while()

### Community 649 - "Entity (Community 649)"
Cohesion: 0.25
Nodes (8): IndustrialStrategies.cs, TargetRandomTile(), GetStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies, TargetPoorestTile(), IndustrialTargetSelectionStrategy(), TryInvokeStrategy(), TargetRichestTile()

### Community 648 - "Entity (Community 648)"
Cohesion: 0.46
Nodes (8): InterzonePresenceManager.cs, InterzonePresenceManager.cs, Update(), Start(), InterzonePresenceManager(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, foreach(), Stop()

### Community 721 - "Entity (Community 721)"
Cohesion: 0.46
Nodes (8): AddSetThresholdWindow.xaml.cs, AddSetThresholdWindow.xaml.cs, OnCancelClick(), AddSetThresholdWindow(), InitializeComponent(), OnAddClick(), if(), Perpetuum.AdminTool.Views

### Community 720 - "Entity (Community 720)"
Cohesion: 0.46
Nodes (8): Issue033EmptyFlockTests.cs, Issue033EmptyFlockTests.cs, TryGetMinSlope_on_a_presence_with_no_flocks_logs_no_exception(), TryGetMaxHomeRange_on_a_presence_with_no_flocks_logs_no_exception(), PresenceWithNoFlocks(), Issue033EmptyFlockTests(), Perpetuum.Tests.Regression, Invoke()

### Community 835 - "Entity (Community 835)"
Cohesion: 0.25
Nodes (8): ZoneDrawRamp.cs, RampSample, HandleRequest(), PerpetuumException(), MixValues(), Perpetuum.RequestHandlers.Zone, using(), ZoneDrawRamp

### Community 834 - "Entity (Community 834)"
Cohesion: 0.25
Nodes (8): Reprocessor.cs, return(), Perpetuum.Services.ProductionEngine.Facilities, GetMaterialMultiplier(), GetFacilityInfo(), GetAdditiveComponent(), GetMaterialExtensionBonus(), foreach()

### Community 776 - "Entity (Community 776)"
Cohesion: 0.46
Nodes (8): PresenceConfigurationReader.cs, PresenceConfigurationReader.cs, PresenceConfigurationReader, if(), Get(), GetAll(), CreatePresenceConfigurationFromRecord(), Perpetuum.Zones.NpcSystem.Presences

### Community 777 - "Entity (Community 777)"
Cohesion: 0.46
Nodes (8): TimerAction.cs, TimerAction.cs, Perpetuum.Timers, CreateWithRandom(), _action(), if(), TimerAction(), Update()

### Community 812 - "Entity (Community 812)"
Cohesion: 0.46
Nodes (8): UnitLock.cs, UnitLock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), if(), Equals(), ToString(), UnitLock()

### Community 811 - "Entity (Community 811)"
Cohesion: 0.46
Nodes (8): MineralScanResultDelete.cs, MineralScanResultDelete.cs, using(), MineralScanResultDelete, foreach(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 809 - "Entity (Community 809)"
Cohesion: 0.46
Nodes (8): TargetBlinderModule.cs, TargetBlinderModule.cs, AddProperty(), if(), Perpetuum.Modules.EffectModules, AcceptVisitor(), TargetBlinderModule(), SetupEffect()

### Community 808 - "Entity (Community 808)"
Cohesion: 0.25
Nodes (8): ProcessManager.cs, while(), UpdateLoop(), Perpetuum.Threading.Process, Stop(), Start(), RemoveProcess(), AddProcess()

### Community 810 - "Entity (Community 810)"
Cohesion: 0.46
Nodes (8): MarketInsertAverageForCF.cs, MarketInsertAverageForCF.cs, MarketInsertAverageForCF(), foreach(), HandleRequest(), if(), using(), Perpetuum.RequestHandlers.Markets

### Community 773 - "Entity (Community 773)"
Cohesion: 0.46
Nodes (8): DiscordPinStateRepository.cs, DiscordPinStateRepository.cs, Upsert(), public(), DiscordPinStateRepository, Perpetuum.Services.EventServices, if(), return()

### Community 772 - "Entity (Community 772)"
Cohesion: 0.25
Nodes (8): LimitiedCapacityContainer.cs, PerpetuumException(), Perpetuum.Containers, GetMaximalQuantity(), CheckCapacityAndThrowIfFailed(), AcceptVisitor(), LimitedCapacityContainer, AddItem()

### Community 824 - "Entity (Community 824)"
Cohesion: 0.54
Nodes (8): IWeatherService.cs, IWeatherService.cs, IWeatherService.cs, IWeatherService, GetCurrentWeather(), SetCurrentWeather(), Perpetuum.Zones, Perpetuum.Services.Weather

### Community 823 - "Entity (Community 823)"
Cohesion: 0.46
Nodes (8): TeleportWithinZone.cs, TeleportWithinZone.cs, TeleportWithinZone(), Perpetuum.Zones.Teleporting.Strategies, if(), catch(), DoTeleportAsync(), Factory()

### Community 816 - "Entity (Community 816)"
Cohesion: 0.46
Nodes (8): TradeSetOffer.cs, TradeSetOffer.cs, lock(), catch(), HandleRequest(), CheckTradersAndThrowIfFailed(), TradeSetOffer(), Perpetuum.RequestHandlers.Trades

### Community 815 - "Entity (Community 815)"
Cohesion: 0.25
Nodes (8): NpcLootView.xaml.cs, while(), OnAddClick(), NpcLootView(), OnReloadClick(), OnSaveClick(), InitializeComponent(), Perpetuum.AdminTool.Views

### Community 829 - "Entity (Community 829)"
Cohesion: 0.25
Nodes (8): RobotInventory.cs, AddItem(), AcceptVisitor(), Perpetuum.Robots, ReloadItems(), RelocateItem(), RobotInventory, SendUpdateToOwnerAsync()

### Community 828 - "Entity (Community 828)"
Cohesion: 0.46
Nodes (8): LockVisitor.cs, LockVisitor.cs, VisitUnitLock(), VisitTerrainLock(), ILockVisitor, VisitLock(), Perpetuum.Zones.Locking, LockVisitor

### Community 814 - "Entity (Community 814)"
Cohesion: 0.46
Nodes (8): TechTreeDonate.cs, TechTreeDonate.cs, Perpetuum.RequestHandlers.TechTree, foreach(), HandleRequest(), if(), using(), TechTreeDonate()

### Community 813 - "Entity (Community 813)"
Cohesion: 0.46
Nodes (8): TradeBegin.cs, TradeBegin.cs, TradeBegin(), Perpetuum.RequestHandlers.Trades, if(), HandleRequest(), catch(), CheckTradersAndThrowIfFailed()

### Community 804 - "Entity (Community 804)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointRequestHandler.cs, NpcSafeSpawnPointRequestHandler.cs, Sender(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), if(), AddSafeSpawnPoint(), SendSafeSpawnPoints()

### Community 794 - "Entity (Community 794)"
Cohesion: 0.46
Nodes (8): GangEffect.cs, GangEffect.cs, OnRemoved(), if(), GangEffect, GetTargets(), Perpetuum.Zones.Effects, OnTick()

### Community 793 - "Entity (Community 793)"
Cohesion: 0.46
Nodes (8): MarketBuyItem.cs, MarketBuyItem.cs, using(), MarketBuyItem(), if(), HandleRequest(), ActivityEvent(), Perpetuum.RequestHandlers.Markets

### Community 796 - "Entity (Community 796)"
Cohesion: 0.46
Nodes (8): IndustrialRemoteControllerModule.cs, IndustrialRemoteControllerModule.cs, Perpetuum.Modules, AddProperty(), if(), CreateAndConfigureRcu(), IndustrialRemoteControllerModule(), SetupEffect()

### Community 802 - "Entity (Community 802)"
Cohesion: 0.46
Nodes (8): ITcpConnection.cs, ITcpConnection.cs, Receive(), Perpetuum.Network, Disconnect(), ITcpConnection, TcpConnectionEventHandler(), Send()

### Community 801 - "Entity (Community 801)"
Cohesion: 0.46
Nodes (8): GangLeave.cs, GangLeave.cs, using(), Perpetuum.RequestHandlers.Gangs, GangLeave(), if(), HandleRequest(), PerpetuumException()

### Community 784 - "Entity (Community 784)"
Cohesion: 0.46
Nodes (8): HunterSelfDestructAI.cs, HunterSelfDestructAI.cs, Perpetuum.Zones.NpcSystem.AI.HunterDrones, HunterSelfDestructAI(), if(), Enter(), RepathToTarget(), Update()

### Community 783 - "Entity (Community 783)"
Cohesion: 0.54
Nodes (8): LootItem.cs, LootItem.cs, LootItem.cs, ToString(), LootItem(), AppendToPacket(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 775 - "Entity (Community 775)"
Cohesion: 0.46
Nodes (8): IChannelRepository.cs, IChannelRepository.cs, Update(), Insert(), Delete(), GetAll(), IChannelRepository, Perpetuum.Services.Channels

### Community 819 - "Entity (Community 819)"
Cohesion: 0.25
Nodes (8): UnitScannerModule.cs, Perpetuum.Zones.Scanning.Modules, BuildScanResultPacket(), if(), foreach(), OnTargetScanned(), UnitScannerModule, ScanItems()

### Community 818 - "Entity (Community 818)"
Cohesion: 0.46
Nodes (8): KioskSubmitItem.cs, KioskSubmitItem.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, KioskSubmitItem, if(), HandleRequest()

### Community 787 - "Entity (Community 787)"
Cohesion: 0.25
Nodes (8): ActiveAI.cs, ToActiveAI(), Enter(), Exit(), SelectPrimaryTarget(), Perpetuum.Zones.NpcSystem.AI, AttackHostile(), Update()

### Community 786 - "Entity (Community 786)"
Cohesion: 0.25
Nodes (8): Robot.cs, StopAllModules(), InitComponents(), foreach(), if(), GetRobotComponent(), CheckEnergySystemAndThrowIfFailed(), ResetTimer()

### Community 817 - "Entity (Community 817)"
Cohesion: 0.46
Nodes (8): SparkSetDefault.cs, SparkSetDefault.cs, Perpetuum.RequestHandlers.Sparks, if(), foreach(), HandleRequest(), SparkSetDefault(), using()

### Community 780 - "Entity (Community 780)"
Cohesion: 0.46
Nodes (8): Trashcan.cs, Trashcan.cs, return(), Perpetuum.Containers.SystemContainers, IsItemTrashed(), MoveToTrash(), Get(), Trashcan

### Community 790 - "Entity (Community 790)"
Cohesion: 0.46
Nodes (8): SystemContainer.cs, SystemContainer.cs, return(), AcceptVisitor(), Perpetuum.Containers.SystemContainers, if(), GetByName(), SystemContainer()

### Community 822 - "Entity (Community 822)"
Cohesion: 0.46
Nodes (8): BlockingInfo.cs, BlockingInfo.cs, SetFlags(), Equals(), return(), Perpetuum.Zones.Terrains, HasFlags(), BlockingInfo()

### Community 779 - "Entity (Community 779)"
Cohesion: 0.46
Nodes (8): UnitVisibility.cs, UnitVisibility.cs, Perpetuum.Units, GetLineOfSight(), if(), ExpiringLosHolder(), UnitVisibility(), ResetLineOfSight()

### Community 778 - "Entity (Community 778)"
Cohesion: 0.46
Nodes (8): MobileTeleportToZoneMap.cs, MobileTeleportToZoneMap.cs, Perpetuum.Zones.Teleporting, MobileTeleportZoneMapCache(), GetAll(), IMobileTeleportToZoneMap, foreach(), GetDestinationZones()

### Community 831 - "Entity (Community 831)"
Cohesion: 0.25
Nodes (8): MissionTarget.cs, if(), ResetMyDictionary(), Log(), PerpetuumException(), CheckTargetConsistency(), SetTargetPosition_ConfigTarget(), switch()

### Community 832 - "Entity (Community 832)"
Cohesion: 0.25
Nodes (8): MissionProcessorStartMission.cs, AdminMissionStartByRequest(), using(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, StartAsync(), StartMission(), MissionStartForRequest(), while()

### Community 830 - "Entity (Community 830)"
Cohesion: 0.25
Nodes (8): SoapClient.cs, MappingException(), GetXmlDocument(), foreach(), BuildHttpWebRequest(), BuildMessageBody(), catch(), Open.Nat.Upnp

### Community 771 - "Entity (Community 771)"
Cohesion: 0.46
Nodes (8): RoamingPresence.cs, RoamingPresence.cs, RoamingPresence(), Perpetuum.Zones.NpcSystem.Presences, OnSpawned(), IRoamingPresence, Log(), OnUpdate()

### Community 782 - "Entity (Community 782)"
Cohesion: 0.25
Nodes (8): FlockConfigurationRepository.cs, PerpetuumException(), foreach(), LoadAllConfig(), Perpetuum.Zones.NpcSystem.Flocks, Insert(), Get(), Update()

### Community 774 - "Entity (Community 774)"
Cohesion: 0.25
Nodes (8): PresenceManager.cs, Update(), Perpetuum.Zones.NpcSystem.Presences, LoadAll(), Factory(), GetPresences(), OnPresenceExpired(), _presenceFactory()

### Community 806 - "Entity (Community 806)"
Cohesion: 0.46
Nodes (8): SetBonusEffectApplicator.cs, SetBonusEffectApplicator.cs, SetBonusEffectApplicator, ApplySetEffect(), if(), foreach(), Perpetuum.Robots.EquipmentSets, Update()

### Community 797 - "Entity (Community 797)"
Cohesion: 0.46
Nodes (8): TimeTracker.cs, TimeTracker.cs, ToString(), TimeTracker(), Reset(), Extend(), Perpetuum.Timers, Update()

### Community 825 - "Entity (Community 825)"
Cohesion: 0.46
Nodes (8): IMineralNodeRepository.cs, IMineralNodeRepository.cs, Insert(), Delete(), GetAll(), IMineralNodeRepository, Update(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 803 - "Entity (Community 803)"
Cohesion: 0.46
Nodes (8): SimpleTileTerraformingOperation.cs, SimpleTileTerraformingOperation.cs, ProduceDirection(), AcceptVisitor(), if(), Perpetuum.Zones.Terrains.Terraforming.Operations, SimpleTileTerraformingOperation(), return()

### Community 821 - "Entity (Community 821)"
Cohesion: 0.46
Nodes (8): SparkTeleportSet.cs, SparkTeleportSet.cs, HandleRequest(), Perpetuum.RequestHandlers.Sparks, PerpetuumException(), SparkTeleportSet(), if(), using()

### Community 798 - "Entity (Community 798)"
Cohesion: 0.46
Nodes (8): TimeKeeper.cs, TimeKeeper.cs, Perpetuum.Timers, TimeKeeper(), Reset(), Start(), SetStart(), Update()

### Community 791 - "Entity (Community 791)"
Cohesion: 0.46
Nodes (8): SeasonWizardWindow.xaml.cs, SeasonWizardWindow.xaml.cs, Perpetuum.AdminTool.Views, OnFinishOrNextClick(), if(), InitializeComponent(), Close(), SeasonWizardWindow()

### Community 640 - "Entity (Community 640)"
Cohesion: 0.46
Nodes (8): AddAutoMarketItemViewModel.cs, AddAutoMarketItemViewModel.cs, OnFilterTextChanged(), AddAutoMarketItemViewModel(), foreach(), MatchesFilter(), if(), Perpetuum.AdminTool.ViewModels

### Community 637 - "Entity (Community 637)"
Cohesion: 0.25
Nodes (8): CorporationData.cs, RemoveFromCache(), GetAnyInfoDictionary(), FlushCache(), Perpetuum.Groups.Corporations, LoadCorporateInfo(), Get(), ToDictionary()

### Community 632 - "Entity (Community 632)"
Cohesion: 0.46
Nodes (8): GateSetName.cs, GateSetName.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), GateSetName, if(), using(), PerpetuumException()

### Community 642 - "Entity (Community 642)"
Cohesion: 0.46
Nodes (8): INpcPresences.cs, INpcPresences.cs, HasActivePresence(), GetActivePresence(), GetAllActivePresences(), GetNextPresence(), Perpetuum.Zones.NpcSystem, INpcPresences

### Community 641 - "Entity (Community 641)"
Cohesion: 0.46
Nodes (8): FittingPresetApply.cs, FittingPresetApply.cs, using(), if(), foreach(), HandleRequest(), FittingPresetApply(), Perpetuum.RequestHandlers.FittingPreset

### Community 644 - "Entity (Community 644)"
Cohesion: 0.46
Nodes (8): ModuleActivator.cs, ModuleActivator.cs, Visit(), TryActiveModule(), ModuleActivator(), Perpetuum.Zones.NpcSystem.AI, if(), Update()

### Community 643 - "Entity (Community 643)"
Cohesion: 0.25
Nodes (8): PersistentArtifactGenerator.cs, while(), GetNextArtifactType(), HasArtifacts(), foreach(), FindArtifactPosition(), GenerateArtifacts(), Perpetuum.Zones.Artifacts.Generators

### Community 647 - "Entity (Community 647)"
Cohesion: 0.46
Nodes (8): InterzonePresenceConfigReader.cs, InterzonePresenceConfigReader.cs, GetAll(), CreatePresenceConfigurationFromRecord(), CreateIZGroupFromRecord(), foreach(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, InterzonePresenceConfigReader

### Community 659 - "Entity (Community 659)"
Cohesion: 0.46
Nodes (8): FlockRow.cs, FlockRow.cs, FlockSnapshot, FlockRow(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Npc

### Community 658 - "Entity (Community 658)"
Cohesion: 0.46
Nodes (8): AddPresenceRowWindow.xaml.cs, AddPresenceRowWindow.xaml.cs, OnAddClick(), AddPresenceRowWindow(), OnCancelClick(), InitializeComponent(), foreach(), Perpetuum.AdminTool.Views

### Community 657 - "Entity (Community 657)"
Cohesion: 0.46
Nodes (8): NpcLootRow.cs, NpcLootRow.cs, NpcLootSnapshot, NpcLootRow(), CreateNew(), ApplySnapshot(), RefreshOriginalFromCurrent(), Perpetuum.AdminTool.Loot

### Community 667 - "Entity (Community 667)"
Cohesion: 0.46
Nodes (8): CharacterProfileRepository.cs, CharacterProfileRepository.cs, GetAllByAccount(), CreateCharacterProfileFromRecord(), CharacterProfileRepository, Get(), GetAll(), Perpetuum.Accounting.Characters

### Community 719 - "Entity (Community 719)"
Cohesion: 0.46
Nodes (8): TechTreeService.cs, TechTreeService.cs, NodeUnlocked(), GetInfo(), AddInfoToDictionary(), GetUnlockedNodes(), Perpetuum.Services.TechTree, TechTreeService()

### Community 718 - "Entity (Community 718)"
Cohesion: 0.46
Nodes (8): ProductionCost.cs, ProductionCost.cs, ProductionCostReader(), IProductionCostReader, Perpetuum.Services.ProductionEngine, GetProductionCostByED(), GetProductionCostModByED(), ProductionCost

### Community 737 - "Entity (Community 737)"
Cohesion: 0.46
Nodes (8): RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator.cs, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators, GenerateNoise(), foreach(), if(), while()

### Community 730 - "Entity (Community 730)"
Cohesion: 0.46
Nodes (8): DamageTakenEventArgs.cs, DamageTakenEventArgs.cs, SensorDampenerEventArgs, Perpetuum.Zones.DamageProcessors, DemobilizerEventArgs, DamageTakenEventArgs, KillingBlowEventArgs, CombatEventArgs

### Community 768 - "Entity (Community 768)"
Cohesion: 0.46
Nodes (8): Spark.cs, Spark.cs, SetRelatedExtensions(), foreach(), DeleteRelatedExtensions(), Perpetuum.Services.Sparks, ToDictionary(), Spark

### Community 765 - "Entity (Community 765)"
Cohesion: 0.46
Nodes (8): NpcSafeSpawnPointsRepository.cs, NpcSafeSpawnPointsRepository.cs, Add(), NpcSafeSpawnPointsRepository(), GetAll(), Delete(), Update(), Perpetuum.Zones.NpcSystem.SafeSpawnPoints

### Community 756 - "Entity (Community 756)"
Cohesion: 0.25
Nodes (8): AutoMarketOrdersViewModel.cs, Translate(), OnCategoryFilterChanged(), OnIsLoadingChanged(), RefreshAsync(), Perpetuum.AdminTool.ViewModels, catch(), AutoMarketOrdersViewModel()

### Community 755 - "Entity (Community 755)"
Cohesion: 0.46
Nodes (8): CorporationLogger.cs, CorporationLogger.cs, SetMemberRole(), GetHistory(), Perpetuum.Groups.Corporations.Loggers, Factory(), CorporationLogger(), WriteLogEventToDb()

### Community 754 - "Entity (Community 754)"
Cohesion: 0.46
Nodes (8): HunterDroneAI.cs, HunterDroneAI.cs, ToHunterSelfDestructAI(), ToHunterPatrolAI(), HunterDroneAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, ToHunterApproachAI(), ToHunterRetreatAI()

### Community 840 - "Entity (Community 840)"
Cohesion: 0.46
Nodes (8): FlagDescriptionConverters.cs, FlagDescriptionConverters.cs, if(), Convert(), CategoryFlagsDescriptionConverter, AttributeFlagsDescriptionConverter, ConvertBack(), Perpetuum.AdminTool.Common

### Community 839 - "Entity (Community 839)"
Cohesion: 0.46
Nodes (8): PresenceRow.cs, PresenceRow.cs, ApplySnapshot(), CreateNew(), RefreshOriginalFromCurrent(), PresenceRow(), Perpetuum.AdminTool.Npc, PresenceSnapshot

### Community 693 - "Entity (Community 693)"
Cohesion: 0.25
Nodes (8): RobotExporter.cs, return(), ExportAsync(), Perpetuum.AdminTool.Export, PartRef(), ParsePartIds(), while(), var()

### Community 692 - "Entity (Community 692)"
Cohesion: 0.25
Nodes (8): BasicPanelViewModel.cs, SuggestDescriptionToken(), BasicPanelViewModel(), LoadFromClone(), Perpetuum.AdminTool.NewItem, OnCategoryFlagsChanged(), OnDefinitionNameChanged(), SuggestName()

### Community 717 - "Entity (Community 717)"
Cohesion: 0.25
Nodes (8): CharacterSocial.cs, SetFriendSocialState(), foreach(), GetFriends(), RemoveFriend(), Perpetuum.Services.Social, GetFriendSocialState(), ToDictionary()

### Community 716 - "Entity (Community 716)"
Cohesion: 0.46
Nodes (8): SessionCountWriter.cs, SessionCountWriter.cs, WriteSessionCountToDb(), Update(), Start(), Perpetuum.Services.Sessions, SessionCountWriter(), Stop()

### Community 688 - "Entity (Community 688)"
Cohesion: 0.25
Nodes (8): LoginQueueService.cs, SendQueueInfoToWaitingClients(), if(), DequeueAccountInfo(), LoginQueueService(), lock(), while(), SignInInfo()

### Community 687 - "Entity (Community 687)"
Cohesion: 0.46
Nodes (8): DockAll.cs, DockAll.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), DockAll(), catch(), using()

### Community 686 - "Entity (Community 686)"
Cohesion: 0.25
Nodes (8): NatDevice.cs, RenewMappings(), catch(), ReleaseMapping(), DeletePortMapAsync(), foreach(), CreatePortMapAsync(), RenewMapping()

### Community 684 - "Entity (Community 684)"
Cohesion: 0.46
Nodes (8): MtProductRepository.cs, MtProductRepository.cs, if(), Get(), GetAll(), CreateMtProductFromRecord(), MtProductRepository, Perpetuum.Accounting

### Community 683 - "Entity (Community 683)"
Cohesion: 0.46
Nodes (8): ILayer.cs, ILayer.cs, SetValue(), Perpetuum.Zones.Terrains, GetArea(), ILayer, GetValue(), SetArea()

### Community 682 - "Entity (Community 682)"
Cohesion: 0.46
Nodes (8): RedeemableItemRedeem.cs, RedeemableItemRedeem.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), foreach(), using(), RedeemableItemRedeem()

### Community 668 - "Entity (Community 668)"
Cohesion: 0.46
Nodes (8): CreateCorporationHangarStorage.cs, CreateCorporationHangarStorage.cs, PerpetuumException(), CreateCorporationHangarStorage(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), using()

### Community 691 - "Entity (Community 691)"
Cohesion: 0.25
Nodes (8): PlantRule.cs, PlantPhase, if(), IsBlocking(), Perpetuum.Zones.Terrains.Materials.Plants, GetNextState(), while(), ToDictionary()

### Community 715 - "Entity (Community 715)"
Cohesion: 0.25
Nodes (8): PBSEffectEmitter.cs, Perpetuum.Zones.PBS.EffectNodes, OnPropertyChanged(), OnApplyEffect(), foreach(), CollectCoreConsumption(), GetTargetUnits(), PBSEffectEmitter

### Community 712 - "Entity (Community 712)"
Cohesion: 0.46
Nodes (8): ILootGenerator.cs, ILootGenerator.cs, ILootGenerator, GetGenerators(), GetInfos(), Generate(), Perpetuum.Services.Looting, ISplittableLootGenerator

### Community 711 - "Entity (Community 711)"
Cohesion: 0.46
Nodes (8): CharacterExtensions.cs, CharacterExtensions.cs, Get(), if(), Clear(), Perpetuum.Services.ExtensionService, CharacterExtensions(), Remove()

### Community 709 - "Entity (Community 709)"
Cohesion: 0.25
Nodes (8): RandomCalibrationProgram.cs, ToDictionary(), CollectComponentsFromIndustrialMissions(), SetTargetDefinition(), OnInsertToDb(), SetComponentsFromRunningTargets(), Perpetuum.Services.ProductionEngine.CalibrationPrograms, ToString()

### Community 699 - "Entity (Community 699)"
Cohesion: 0.25
Nodes (8): Coin.cs, CreateASICoin(), PerpetuumException(), AddInfoToDictionary(), Perpetuum.Services.ItemShop, CreateTMCoin(), if(), RemoveFromContainer()

### Community 700 - "Entity (Community 700)"
Cohesion: 0.46
Nodes (8): TeleportToAnotherZone.cs, TeleportToAnotherZone.cs, DoTeleportAsync(), DoTeleport(), Factory(), if(), TeleportToAnotherZone(), Perpetuum.Zones.Teleporting.Strategies

### Community 705 - "Entity (Community 705)"
Cohesion: 0.46
Nodes (8): CentralBank.cs, CentralBank.cs, Update(), AddAmount(), SubAmount(), Perpetuum.Common, ICentralBank, CentralBank

### Community 710 - "Entity (Community 710)"
Cohesion: 0.46
Nodes (8): ExtensionBonus.cs, ExtensionBonus.cs, Perpetuum.Services.ExtensionService, Equals(), GetHashCode(), if(), ExtensionBonus(), ToDictionary()

### Community 685 - "Entity (Community 685)"
Cohesion: 0.25
Nodes (8): GrowthStates.cs, OnSpawned(), NPCBaseSpawnState(), GrowthState(), NPCBaseGrowthState(), GrowSpawnState(), if(), for()

### Community 845 - "Entity (Community 845)"
Cohesion: 0.46
Nodes (8): DeliveryHelper.cs, DeliveryHelper.cs, Factory(), DeliveryHelper(), AddKeys(), EnqueueProgressInfo(), if(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 753 - "Entity (Community 753)"
Cohesion: 0.46
Nodes (8): CorporationWallet.cs, CorporationWallet.cs, SetBalance(), GetBalance(), OnBalanceUpdating(), OnCommited(), Perpetuum.Groups.Corporations, CorporationWallet()

### Community 723 - "Entity (Community 723)"
Cohesion: 0.46
Nodes (8): AddLanguageWindow.xaml.cs, AddLanguageWindow.xaml.cs, Perpetuum.AdminTool.Views, AddLanguageWindow(), OnCancelClick(), OnAddClick(), if(), InitializeComponent()

### Community 724 - "Entity (Community 724)"
Cohesion: 0.46
Nodes (8): SpeedMaxProperty.cs, SpeedMaxProperty.cs, IsRelated(), if(), CalculateValue(), Perpetuum.Units.ItemProperties, SpeedMaxProperty(), switch()

### Community 654 - "Entity (Community 654)"
Cohesion: 0.46
Nodes (8): ActiveHackingSAP.cs, ActiveHackingSAP.cs, OnModuleUse(), ActiveHackingSAP(), AppendTopScoresToPacket(), AppendPlayerTopScoresToPacket(), IncrementPlayerScore(), Perpetuum.Zones.Intrusion

### Community 653 - "Entity (Community 653)"
Cohesion: 0.46
Nodes (8): MissionLogList.cs, MissionLogList.cs, RecordToMissionHistory(), MissionLogList, HandleRequest(), if(), GetMissionLog(), Perpetuum.RequestHandlers.Missions

### Community 769 - "Entity (Community 769)"
Cohesion: 0.46
Nodes (8): InfiniteBoxContainer.cs, InfiniteBoxContainer.cs, AcceptVisitor(), Create(), if(), InfiniteBoxContainer, return(), Perpetuum.Containers

### Community 785 - "Entity (Community 785)"
Cohesion: 0.46
Nodes (8): RandomMovement.cs, RandomMovement.cs, Start(), SelectRandomDirection(), RandomMovement(), if(), Perpetuum.Zones.Movements, Update()

### Community 846 - "Entity (Community 846)"
Cohesion: 0.46
Nodes (8): Program.cs, Program.cs, Main(), foreach(), if(), DisplayException(), Perpetuum.Server, catch()

### Community 792 - "Entity (Community 792)"
Cohesion: 0.25
Nodes (8): CombatDroneAI.cs, UpdatePrimaryTarget(), BuildPath(), SetLock(), SetPrimaryUpdateDelay(), CombatDroneAI(), if(), while()

### Community 788 - "Entity (Community 788)"
Cohesion: 0.25
Nodes (8): PBSHighwayHandler.cs, PBSHighwayHandler(), for(), if(), foreach(), Init(), ProcessStuff(), ProcessEnquedAreas()

### Community 826 - "Entity (Community 826)"
Cohesion: 0.46
Nodes (8): Undock.cs, Undock.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), CheckUndockConditionsAndThrowIfFailed(), PerpetuumException(), Undock

### Community 820 - "Entity (Community 820)"
Cohesion: 0.46
Nodes (8): StackItems.cs, StackItems.cs, Perpetuum.RequestHandlers.Zone.Containers, CheckContainerType(), HandleRequest(), CheckFieldTerminalRange(), using(), StackItems

### Community 805 - "Entity (Community 805)"
Cohesion: 0.46
Nodes (8): ZoneUnitReader.cs, ZoneUnitReader.cs, if(), CreateUnit(), GetAll(), catch(), ZoneUnitReader(), Perpetuum.Zones.ZoneEntityRepositories

### Community 833 - "Entity (Community 833)"
Cohesion: 0.46
Nodes (8): EntitiesModule.cs, EntitiesModule.cs, NamedParameter(), EntitiesModule, Load(), InitItems(), foreach(), Perpetuum.Bootstrapper.Modules

### Community 795 - "Entity (Community 795)"
Cohesion: 0.46
Nodes (8): ListContainer.cs, ListContainer.cs, ListContainer, HandleRequest(), CheckFieldTerminalRange(), CheckContainerType(), using(), Perpetuum.RequestHandlers.Zone.Containers

### Community 827 - "Entity (Community 827)"
Cohesion: 0.25
Nodes (8): RobotComponent.cs, IsRobotAllowed(), EquipModule(), InitModules(), if(), foreach(), ChangeModule(), return()

### Community 800 - "Entity (Community 800)"
Cohesion: 0.25
Nodes (8): TranslationsViewModel.cs, TryAddKey(), TranslationsViewModel(), RemoveSelected(), Save(), Perpetuum.AdminTool.ViewModels, Load(), TryAddLanguage()

### Community 789 - "Entity (Community 789)"
Cohesion: 0.46
Nodes (8): OutpostDecay.cs, OutpostDecay.cs, OutpostDecay(), DoDecay(), if(), OnUpdate(), ResetDecayTimer(), Perpetuum.Zones.Intrusion

### Community 781 - "Entity (Community 781)"
Cohesion: 0.25
Nodes (8): EffectBuilder.cs, foreach(), if(), EffectBuilder(), WithDuration(), WithOwner(), Build(), WithPropertyModifier()

### Community 807 - "Entity (Community 807)"
Cohesion: 0.46
Nodes (8): SupportRemoteControllerModule.cs, SupportRemoteControllerModule.cs, Perpetuum.Modules, AddProperty(), if(), CreateAndConfigureRcu(), SupportRemoteControllerModule(), SetupEffect()

### Community 799 - "Entity (Community 799)"
Cohesion: 0.46
Nodes (8): GangSetRole.cs, GangSetRole.cs, Perpetuum.RequestHandlers.Gangs, GangSetRole(), if(), HandleRequest(), using(), PerpetuumException()

### Community 635 - "Entity (Community 635)"
Cohesion: 0.46
Nodes (8): AttributeFlagsPickerViewModel.cs, AttributeFlagsPickerViewModel.cs, if(), BitItem(), ComposeValue(), AttributeFlagsPickerViewModel(), foreach(), Perpetuum.AdminTool.ViewModels

### Community 660 - "Entity (Community 660)"
Cohesion: 0.25
Nodes (8): EnumerableExtensions.cs, return(), Perpetuum, action(), default(), for(), IsNullOrEmpty(), while()

### Community 770 - "Entity (Community 770)"
Cohesion: 0.46
Nodes (8): NpcReinforcementsRepository.cs, NpcReinforcementsRepository.cs, NpcReinforcementsRepository, CreateFromRecord(), CreateNpcBossAddSpawn(), NpcReinforcements(), CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements

### Community 838 - "Entity (Community 838)"
Cohesion: 0.46
Nodes (8): CommandsModule.cs, CommandsModule.cs, Load(), CommandsModule, GetCommands(), typeof(), Perpetuum.Bootstrapper.Modules, foreach()

### Community 740 - "Entity (Community 740)"
Cohesion: 0.25
Nodes (8): ContainerLogger.cs, Perpetuum.Containers, ClearLog(), and(), ContainerLogEntry, LogsToDictionary(), in(), SaveToDb()

### Community 731 - "Entity (Community 731)"
Cohesion: 0.25
Nodes (8): DamageProcessor.cs, while(), Perpetuum.Zones.DamageProcessors, ProcessFirstDamage(), CalculateKersValue(), TakeDamage(), foreach(), CalculateAbsorbedDamage()

### Community 729 - "Entity (Community 729)"
Cohesion: 0.25
Nodes (8): MissionLocation.cs, UpdatePositionById(), GetSolvableRandomMissionsAtLocation(), MissionLocation(), if(), PerpetuumException(), GetRaceSpecificCoinDefinition(), Visit()

### Community 722 - "Entity (Community 722)"
Cohesion: 0.46
Nodes (8): Process.cs, Process.cs, Start(), AnonymousProcess(), Create(), Perpetuum.Threading.Process, Update(), Stop()

### Community 761 - "Entity (Community 761)"
Cohesion: 0.25
Nodes (8): SlopeLayer.cs, Perpetuum.Zones.Terrains, CalculateSlope(), OnAltitudeAreaUpdated(), if(), OnAltitudeUpdated(), SetValue(), return()

### Community 760 - "Entity (Community 760)"
Cohesion: 0.46
Nodes (8): GenerateMineralNode.cs, GenerateMineralNode.cs, VisitMineralLayer(), Perpetuum.Zones.Terrains.Materials.Minerals.Actions, Execute(), if(), GenerateMineralNode(), VisitGravelLayer()

### Community 750 - "Entity (Community 750)"
Cohesion: 0.46
Nodes (8): RandomPassablePositionFinder.cs, RandomPassablePositionFinder.cs, while(), Perpetuum.Zones.Finders.PositionFinders, FindPositionWithinIsland(), Find(), if(), RandomPassablePositionFinder()

### Community 747 - "Entity (Community 747)"
Cohesion: 0.25
Nodes (8): Transactional.cs, SetValue(), Commit(), Rollback(), Perpetuum.Data, GetValue(), Prepare(), Transactional

### Community 702 - "Entity (Community 702)"
Cohesion: 0.25
Nodes (8): InsuranceHelper.cs, DeleteInsurance(), return(), DeleteAndInform(), IsInsured(), if(), InsuranceHelper(), SendInsuranceListToCharacter()

### Community 701 - "Entity (Community 701)"
Cohesion: 0.46
Nodes (8): TrainingDockingBase.cs, TrainingDockingBase.cs, Perpetuum.Zones.Training, AcceptVisitor(), if(), GetTrainingCorporation(), TrainingDockingBase(), return()

### Community 1061 - "Entity (Community 1061)"
Cohesion: 0.52
Nodes (7): COTEffect.cs, COTEffect.cs, if(), CoTEffect, SetCorePerTick(), Perpetuum.Zones.Effects, OnTick()

### Community 1060 - "Entity (Community 1060)"
Cohesion: 0.52
Nodes (7): CharacterDelete.cs, CharacterDelete.cs, Perpetuum.RequestHandlers.Characters, using(), CharacterDelete(), if(), HandleRequest()

### Community 1081 - "Entity (Community 1081)"
Cohesion: 0.52
Nodes (7): IZoneUnitRepository.cs, IZoneUnitRepository.cs, Insert(), Delete(), IZoneUnitRepository, Perpetuum.Zones.ZoneEntityRepositories, Update()

### Community 1080 - "Entity (Community 1080)"
Cohesion: 0.52
Nodes (7): IEquipmentSetRepository.cs, IEquipmentSetRepository.cs, GetSetIdsForDefinition(), Init(), Perpetuum.Robots.EquipmentSets, IEquipmentSetRepository, GetThresholds()

### Community 872 - "Entity (Community 872)"
Cohesion: 0.52
Nodes (7): ChannelCreateForTerminals.cs, ChannelCreateForTerminals.cs, HandleRequest(), ChannelCreateForTerminals(), foreach(), if(), Perpetuum.RequestHandlers.Channels

### Community 871 - "Entity (Community 871)"
Cohesion: 0.52
Nodes (7): ZoneSetRuntimeZoneEntityName.cs, ZoneSetRuntimeZoneEntityName.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneSetRuntimeZoneEntityName, if()

### Community 987 - "Entity (Community 987)"
Cohesion: 0.52
Nodes (7): CompositeLootGenerator.cs, CompositeLootGenerator.cs, CompositeLootGenerator(), GetInfos(), foreach(), Perpetuum.Services.Looting, Generate()

### Community 986 - "Entity (Community 986)"
Cohesion: 0.52
Nodes (7): ILootService.cs, ILootService.cs, Perpetuum.Services.Looting, GetFlockLootInfos(), ILootService, GetNpcLootInfos(), GetIntrusionLootInfos()

### Community 985 - "Entity (Community 985)"
Cohesion: 0.52
Nodes (7): LootItemRepositoryExtensions.cs, LootItemRepositoryExtensions.cs, Perpetuum.Services.Looting, if(), AddWithStack(), AddMany(), foreach()

### Community 880 - "Entity (Community 880)"
Cohesion: 0.52
Nodes (7): AccountUnban.cs, AccountUnban.cs, AccountUnban(), if(), HandleRequest(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 879 - "Entity (Community 879)"
Cohesion: 0.52
Nodes (7): SocialBlockFriend.cs, SocialBlockFriend.cs, HandleRequest(), SocialBlockFriend, Perpetuum.RequestHandlers.Socials, using(), if()

### Community 937 - "Entity (Community 937)"
Cohesion: 0.52
Nodes (7): InsuranceQueryTests.cs, InsuranceQueryTests.cs, The_insurance_prices_query_runs_and_returns_the_expected_columns(), InsuranceQueryTests, The_insurance_price_recalculation_procedure_exists(), The_insurance_prices_columns_have_the_types_the_code_reads_them_as(), Perpetuum.Tests.Integration.Data

### Community 936 - "Entity (Community 936)"
Cohesion: 0.29
Nodes (7): WebberModule.cs, SetupEffect(), OnApplyingEffect(), AcceptVisitor(), AddProperty(), CanApplyEffect(), Perpetuum.Modules.EffectModules

### Community 1120 - "Entity (Community 1120)"
Cohesion: 0.29
Nodes (7): DockingBaseHelper.cs, DockingBaseHelper(), CreateUnit(), if(), GetAllPublicDockingBases(), UnitHelper(), return()

### Community 1119 - "Entity (Community 1119)"
Cohesion: 0.52
Nodes (7): TimerList.cs, TimerList.cs, foreach(), Perpetuum.Timers, TimerList, Update(), Add()

### Community 869 - "Entity (Community 869)"
Cohesion: 0.52
Nodes (7): CorporationHangarPayRent.cs, CorporationHangarPayRent.cs, using(), CorporationHangarPayRent, if(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 868 - "Entity (Community 868)"
Cohesion: 0.29
Nodes (7): DbQuery.cs, SetParameter(), ExecuteHelper(), DbQuery(), Execute(), if(), foreach()

### Community 961 - "Entity (Community 961)"
Cohesion: 0.52
Nodes (7): DbLogger.cs, DbLogger.cs, Perpetuum.Common.Loggers, Log(), PerpetuumException(), BuildCommand(), if()

### Community 960 - "Entity (Community 960)"
Cohesion: 0.52
Nodes (7): ZoneGetZoneObjectDebugInfo.cs, ZoneGetZoneObjectDebugInfo.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException(), if(), ZoneGetZoneObjectDebugInfo()

### Community 933 - "Entity (Community 933)"
Cohesion: 0.52
Nodes (7): SeasonStatisticsViewModel.cs, SeasonStatisticsViewModel.cs, foreach(), Perpetuum.AdminTool.ViewModels, LoadAsync(), Refresh(), SeasonStatisticsViewModel()

### Community 934 - "Entity (Community 934)"
Cohesion: 0.29
Nodes (7): SensorDampenerModule.cs, OnApplyingEffect(), SetupEffect(), Perpetuum.Modules.EffectModules, OnError(), CanApplyEffect(), AcceptVisitor()

### Community 1102 - "Entity (Community 1102)"
Cohesion: 0.29
Nodes (7): PassiveHackingSAP.cs, foreach(), CheckPlayersInRange(), if(), PassiveHackingSAP(), CheckInactivePlayers(), UpdatePlayerScores()

### Community 1101 - "Entity (Community 1101)"
Cohesion: 0.52
Nodes (7): CoreBoosterModule.cs, CoreBoosterModule.cs, Perpetuum.Modules, OnAction(), if(), CoreBoosterModule(), ConsumeAmmo()

### Community 968 - "Entity (Community 968)"
Cohesion: 0.52
Nodes (7): SettingsLoader.cs, SettingsLoader.cs, SettingsLoader(), Perpetuum.Common, foreach(), LoadSettingsFromFile(), if()

### Community 967 - "Entity (Community 967)"
Cohesion: 0.52
Nodes (7): MissionDeliver.cs, MissionDeliver.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionDeliver()

### Community 974 - "Entity (Community 974)"
Cohesion: 0.52
Nodes (7): HostStateService.cs, HostStateService.cs, HostStateService, catch(), OnStateChanged(), if(), Perpetuum.Host

### Community 973 - "Entity (Community 973)"
Cohesion: 0.52
Nodes (7): CharacterWizardData.cs, CharacterWizardData.cs, CreateCharacterWizardData(), Perpetuum.RequestHandlers.Characters, LoadCwData(), CharacterWizardData(), HandleRequest()

### Community 983 - "Entity (Community 983)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector.cs, CombatPrimaryLockSelectionStrategySelector(), Create(), TryUseStrategy(), CombatPrimaryLockSelectionStrategyBuilder(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 982 - "Entity (Community 982)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategyBuilder.cs, IndustrialPrimaryLockSelectionStrategyBuilder.cs, Build(), WithStrategy(), IndustrialPrimaryLockSelectionStrategySelector(), Perpetuum.Zones.NpcSystem.TargettingStrategies, IndustrialPrimaryLockSelectionStrategyBuilder()

### Community 1114 - "Entity (Community 1114)"
Cohesion: 0.52
Nodes (7): EnumIntConverter.cs, EnumIntConverter.cs, EnumIntConverter, Convert(), ConvertBack(), Perpetuum.AdminTool.Common, if()

### Community 1113 - "Entity (Community 1113)"
Cohesion: 0.29
Nodes (7): GameAdminCommands.cs, IsAdmin(), TryParseAdminCommand(), IsAdminCommand(), CommandDelegate(), Perpetuum.Services.Channels.ChatCommands, commandMethod()

### Community 854 - "Entity (Community 854)"
Cohesion: 0.52
Nodes (7): ConnectionStringSupport.cs, ConnectionStringSupport.cs, FindUnsupportedKeywords(), catch(), if(), Perpetuum.Data, foreach()

### Community 853 - "Entity (Community 853)"
Cohesion: 0.52
Nodes (7): IAccountRepository.cs, IAccountRepository.cs, GetBySteamId(), Perpetuum.Accounting, GetAccessLevel(), Get(), IAccountRepository

### Community 1058 - "Entity (Community 1058)"
Cohesion: 0.52
Nodes (7): IZoneEffectHandler.cs, IZoneEffectHandler.cs, IZoneEffectHandler, AddEffect(), RemoveEffect(), Perpetuum.Zones.Effects.ZoneEffects, OnEnterZone()

### Community 1057 - "Entity (Community 1057)"
Cohesion: 0.52
Nodes (7): Kiosk.cs, Kiosk.cs, Kiosk(), if(), AcceptVisitor(), Perpetuum.Services.MissionEngine.MissionStructures, GetKioskInfo()

### Community 1062 - "Entity (Community 1062)"
Cohesion: 0.29
Nodes (7): SeasonsViewModel.cs, catch(), OnPropertyChanged(), NavigateToSeason(), NewSeason(), LoadAsync(), ShowPackagesPanel()

### Community 881 - "Entity (Community 881)"
Cohesion: 0.52
Nodes (7): AccountDelete.cs, AccountDelete.cs, if(), HandleRequest(), AccountDelete(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException()

### Community 1105 - "Entity (Community 1105)"
Cohesion: 0.29
Nodes (7): HunterApproachAI.cs, ToHunterSelfDestructAI(), Enter(), ToHunterRetreatAI(), ToHunterPatrolAI(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update()

### Community 1104 - "Entity (Community 1104)"
Cohesion: 0.29
Nodes (7): DestructionSAP.cs, OnDamageTaken(), Perpetuum.Zones.Intrusion, OnTakeOver(), IncrementNpcScore(), foreach(), IncrementPlayerScore()

### Community 850 - "Entity (Community 850)"
Cohesion: 0.52
Nodes (7): MissionStart.cs, MissionStart.cs, if(), HandleRequest(), using(), Perpetuum.RequestHandlers.Missions, MissionStart()

### Community 849 - "Entity (Community 849)"
Cohesion: 0.52
Nodes (7): PbsSetReimburseInfo.cs, PbsSetReimburseInfo.cs, using(), Perpetuum.RequestHandlers, PBSSetReimburseInfo, if(), HandleRequest()

### Community 857 - "Entity (Community 857)"
Cohesion: 0.52
Nodes (7): TranslationRow.cs, TranslationRow.cs, HasValue(), if(), OnPropertyChanged(), TranslationRow, Perpetuum.AdminTool.Translations

### Community 858 - "Entity (Community 858)"
Cohesion: 0.29
Nodes (7): AttackCombatDroneAI.cs, Exit(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Update(), ToRetreatCombatDroneAI(), UpdateHostile(), ToAggressorAI()

### Community 1001 - "Entity (Community 1001)"
Cohesion: 0.52
Nodes (7): ITechTreeService.cs, ITechTreeService.cs, AddInfoToDictionary(), ITechTreeService, Perpetuum.Services.TechTree, NodeUnlocked(), GetUnlockedNodes()

### Community 1000 - "Entity (Community 1000)"
Cohesion: 0.52
Nodes (7): TerrainDegradeOperation.cs, TerrainDegradeOperation.cs, Perpetuum.Zones.Terrains.Terraforming, DoTerraform(), AcceptVisitor(), TerrainDegradeOperation(), Prepare()

### Community 1007 - "Entity (Community 1007)"
Cohesion: 0.52
Nodes (7): IPresenceManager.cs, IPresenceManager.cs, GetPresences(), Perpetuum.Zones.NpcSystem.Presences, AddPresence(), CreatePresence(), IPresenceManager

### Community 1006 - "Entity (Community 1006)"
Cohesion: 0.29
Nodes (7): EnergyVampireModule.cs, AddProperty(), AcceptVisitor(), OnAction(), OnError(), Perpetuum.Modules, ModifyValueByReactorRadiation()

### Community 1005 - "Entity (Community 1005)"
Cohesion: 0.52
Nodes (7): IntrusionScannerAmmo.cs, IntrusionScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, IntrusionScannerAmmo(), if(), AcceptVisitor(), ModifyCycleTime()

### Community 904 - "Entity (Community 904)"
Cohesion: 0.52
Nodes (7): BitmapExtensions.cs, BitmapExtensions.cs, using(), if(), for(), action(), Perpetuum

### Community 905 - "Entity (Community 905)"
Cohesion: 0.52
Nodes (7): CorporationSearch.cs, CorporationSearch.cs, if(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), PerpetuumException(), CorporationSearch

### Community 1004 - "Entity (Community 1004)"
Cohesion: 0.52
Nodes (7): SparkTeleportDelete.cs, SparkTeleportDelete.cs, Perpetuum.RequestHandlers.Sparks, using(), if(), SparkTeleportDelete(), HandleRequest()

### Community 1003 - "Entity (Community 1003)"
Cohesion: 0.52
Nodes (7): CorporationSetMembersNeutral.cs, CorporationSetMembersNeutral.cs, foreach(), HandleRequest(), CorporationSetMembersNeutral(), Perpetuum.RequestHandlers.Corporations, using()

### Community 998 - "Entity (Community 998)"
Cohesion: 0.29
Nodes (7): Trade.cs, Perpetuum.Services.Trading, Factory(), GetItems(), SetOffer(), TransferItems(), SendFinishCommand()

### Community 997 - "Entity (Community 997)"
Cohesion: 0.52
Nodes (7): Disposable.cs, Disposable.cs, if(), Create(), Perpetuum.Threading, Dispose(), AnonymousDisposable()

### Community 908 - "Entity (Community 908)"
Cohesion: 0.52
Nodes (7): PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility.cs, PBSSetTerritoryVisibility, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), if()

### Community 909 - "Entity (Community 909)"
Cohesion: 0.52
Nodes (7): ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost.cs, ExtensionBuyEpBoost(), if(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 943 - "Entity (Community 943)"
Cohesion: 0.52
Nodes (7): ProximityProbeRegisterSet.cs, ProximityProbeRegisterSet.cs, if(), ProximityProbeRegisterSet(), Perpetuum.RequestHandlers, using(), HandleRequest()

### Community 944 - "Entity (Community 944)"
Cohesion: 0.52
Nodes (7): RobotTemplateRequestHandler.cs, RobotTemplateRequestHandler.cs, Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateList(), RobotTemplateRequestHandler(), SendRobotTemplateListWhenTransactionCompleted()

### Community 935 - "Entity (Community 935)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid.cs, ZoneDrawBlockingByEid(), PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 942 - "Entity (Community 942)"
Cohesion: 0.52
Nodes (7): ProductionLineStart.cs, ProductionLineStart.cs, Perpetuum.RequestHandlers.Production, ProductionLineStart(), if(), HandleRequest(), using()

### Community 953 - "Entity (Community 953)"
Cohesion: 0.52
Nodes (7): IIPAddressesProvider.cs, IIPAddressesProvider.cs, DnsAddresses(), UnicastAddresses(), IIPAddressesProvider, Open.Nat.Utils, GatewayAddresses()

### Community 952 - "Entity (Community 952)"
Cohesion: 0.52
Nodes (7): Argument.cs, Argument.cs, PerpetuumException(), Check(), Perpetuum, if(), Argument()

### Community 1027 - "Entity (Community 1027)"
Cohesion: 0.52
Nodes (7): ITradeService.cs, ITradeService.cs, ITradeService, Perpetuum.Services.Trading, ClearTrade(), GetTrade(), AddTrade()

### Community 1026 - "Entity (Community 1026)"
Cohesion: 0.29
Nodes (7): InsuraceFacility.cs, foreach(), GetInsurancePrice(), InsuranceBuy(), if(), return(), InsuraceFacility()

### Community 1025 - "Entity (Community 1025)"
Cohesion: 0.52
Nodes (7): PackagesView.xaml.cs, PackagesView.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), OnReloadClick(), if(), PackagesView()

### Community 917 - "Entity (Community 917)"
Cohesion: 0.52
Nodes (7): ItemRepairer.cs, ItemRepairer.cs, foreach(), Perpetuum.Items, Visit(), Repair(), ItemRepairer

### Community 916 - "Entity (Community 916)"
Cohesion: 0.52
Nodes (7): ZoneDrawAllDecors.cs, ZoneDrawAllDecors.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawAllDecors, foreach(), catch(), HandleRequest()

### Community 956 - "Entity (Community 956)"
Cohesion: 0.52
Nodes (7): Neuralyzer.cs, Neuralyzer.cs, Perpetuum.Modules, foreach(), if(), NeuralyzerModule(), OnAction()

### Community 955 - "Entity (Community 955)"
Cohesion: 0.52
Nodes (7): SapAttackersRepository.cs, SapAttackersRepository.cs, SapAttackers(), Perpetuum.Zones.NpcSystem.SapAttackers, CreateFromRecord(), CreateSapAttackersSpawn(), SapAttackersRepository

### Community 954 - "Entity (Community 954)"
Cohesion: 0.52
Nodes (7): SignInSteam.cs, SignInSteam.cs, SignInSteam(), Perpetuum.RequestHandlers, if(), LoadAccount(), PerpetuumException()

### Community 976 - "Entity (Community 976)"
Cohesion: 0.29
Nodes (7): OutpostFacilities.cs, OutpostRepair, OutpostMill, OutpostRefinery, OutpostPrototyper, Perpetuum.Services.ProductionEngine, OutpostResearchLab

### Community 975 - "Entity (Community 975)"
Cohesion: 0.29
Nodes (7): ReprocessSessionMember.cs, Perpetuum.Services.ProductionEngine, WriteToSql(), Init(), ToDictionary(), Factory(), for()

### Community 962 - "Entity (Community 962)"
Cohesion: 0.52
Nodes (7): MarketGetInfo.cs, MarketGetInfo.cs, foreach(), catch(), HandleRequest(), MarketGetInfo, Perpetuum.RequestHandlers.Markets

### Community 992 - "Entity (Community 992)"
Cohesion: 0.52
Nodes (7): ProfitingOwnerSelector.cs, ProfitingOwnerSelector.cs, Visit(), ProfitingOwnerSelector, if(), GetProfitingOwner(), Perpetuum.Services.MarketEngine

### Community 991 - "Entity (Community 991)"
Cohesion: 0.29
Nodes (7): HighScoreService.cs, UpdateHighScore(), where(), GetCharacterHighScores(), GetHighScores(), Perpetuum.Services.HighScores, HighScoreService

### Community 856 - "Entity (Community 856)"
Cohesion: 0.52
Nodes (7): SqlLiteral.cs, SqlLiteral.cs, Perpetuum.AdminTool.Editing, Identifier(), OfNullableLong(), OfNullableInt(), Of()

### Community 894 - "Entity (Community 894)"
Cohesion: 0.29
Nodes (7): SeasonWizardViewModel.cs, ActivityTypeOption(), ScoringModeOption(), OnPropertyChanged(), ValidateStep1(), foreach(), if()

### Community 893 - "Entity (Community 893)"
Cohesion: 0.52
Nodes (7): PresenceFlocksWindow.xaml.cs, PresenceFlocksWindow.xaml.cs, OnCloseClick(), InitializeComponent(), PresenceFlocksWindow(), OnReloadClick(), Perpetuum.AdminTool.Views

### Community 990 - "Entity (Community 990)"
Cohesion: 0.29
Nodes (7): MarketPriceCollector.cs, GetAveragePriceByMarket(), InsertAveragePrice(), GetBaseEid(), CreateCollector(), Perpetuum.Services.MarketEngine, IsVisible()

### Community 860 - "Entity (Community 860)"
Cohesion: 0.52
Nodes (7): EconomyInsuranceView.xaml.cs, EconomyInsuranceView.xaml.cs, if(), InitializeComponent(), EconomyInsuranceView(), OnLoaded(), Perpetuum.AdminTool.Views

### Community 859 - "Entity (Community 859)"
Cohesion: 0.52
Nodes (7): ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition.cs, ZoneCleanBlockingByDefinition(), Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), if()

### Community 1093 - "Entity (Community 1093)"
Cohesion: 0.52
Nodes (7): AppSettingsStore.cs, AppSettingsStore.cs, if(), Perpetuum.AdminTool.Settings, Save(), Load(), AppSettingsStore

### Community 1094 - "Entity (Community 1094)"
Cohesion: 0.52
Nodes (7): IntrusionSetDefenseThreshold.cs, IntrusionSetDefenseThreshold.cs, Perpetuum.RequestHandlers.Intrusion, using(), IntrusionSetDefenseThreshold, HandleRequest(), if()

### Community 878 - "Entity (Community 878)"
Cohesion: 0.52
Nodes (7): SocialDeleteFriend.cs, SocialDeleteFriend.cs, using(), Perpetuum.RequestHandlers.Socials, if(), HandleRequest(), SocialDeleteFriend

### Community 877 - "Entity (Community 877)"
Cohesion: 0.52
Nodes (7): ZoneItemShopList.cs, ZoneItemShopList.cs, ZoneItemShopList, HandleRequest(), if(), PerpetuumException(), Perpetuum.RequestHandlers.Zone

### Community 903 - "Entity (Community 903)"
Cohesion: 0.52
Nodes (7): CorporationInviteReply.cs, CorporationInviteReply.cs, HandleRequest(), CorporationInviteReply(), if(), Perpetuum.RequestHandlers.Corporations, using()

### Community 1108 - "Entity (Community 1108)"
Cohesion: 0.29
Nodes (7): MissionHelper.cs, switch(), ReadMissionInProgressByRecord(), foreach(), if(), FindMyStructure(), for()

### Community 902 - "Entity (Community 902)"
Cohesion: 0.52
Nodes (7): CharacterExtensionMethods.cs, CharacterExtensionMethods.cs, ToCharacter(), GetCharacterIDs(), Perpetuum.Accounting.Characters, if(), foreach()

### Community 1109 - "Entity (Community 1109)"
Cohesion: 0.52
Nodes (7): Heuristic.cs, Heuristic.cs, Perpetuum.PathFinders, Calculate(), _calculator(), HeuristicCalculator(), Heuristic()

### Community 1045 - "Entity (Community 1045)"
Cohesion: 0.52
Nodes (7): TrainingArtifactLootGenerator.cs, TrainingArtifactLootGenerator.cs, if(), GenerateLoot(), ArtifactLootItems(), TrainingArtifactLootGenerator(), Perpetuum.Zones.Artifacts.Generators.Loot

### Community 1044 - "Entity (Community 1044)"
Cohesion: 0.29
Nodes (7): MissionTargetInProgress.cs, PerpetuumException(), MissionTargetInProgress(), if(), WriteSuccessLog(), AdvanceTarget_WithQuantity(), Advance_SimpleTarget()

### Community 1047 - "Entity (Community 1047)"
Cohesion: 0.52
Nodes (7): StealthModule.cs, StealthModule.cs, CalculateCorePerTick(), SetupEffect(), Perpetuum.Modules.EffectModules, StealthModule(), AddProperty()

### Community 1046 - "Entity (Community 1046)"
Cohesion: 0.52
Nodes (7): GathererModule.cs, GathererModule.cs, if(), GathererModule(), Perpetuum.Modules, OnGathererMaterial(), CalculateEp()

### Community 1048 - "Entity (Community 1048)"
Cohesion: 0.29
Nodes (7): TerrainExtensions.cs, if(), ClearPlantBlocking(), DamageToPlantOnArea(), for(), IsBlocked(), IsPassable()

### Community 1059 - "Entity (Community 1059)"
Cohesion: 0.52
Nodes (7): IIndustrialValueManager.cs, IIndustrialValueManager.cs, Remove(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IIndustrialValueManager, Contains(), Clear()

### Community 1064 - "Entity (Community 1064)"
Cohesion: 0.52
Nodes (7): AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow.xaml.cs, AddTemplateRelationRowWindow(), Perpetuum.AdminTool.Views, OnCancelClick(), InitializeComponent(), OnAddClick()

### Community 1063 - "Entity (Community 1063)"
Cohesion: 0.52
Nodes (7): ZoneArtifactRepository.cs, ZoneArtifactRepository.cs, InsertArtifact(), ZoneArtifactRepository(), DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, values()

### Community 1072 - "Entity (Community 1072)"
Cohesion: 0.52
Nodes (7): ShieldHardenerModule.cs, ShieldHardenerModule.cs, ShieldHardenerModule(), CreateEffect(), GetProperties(), Perpetuum.Modules.EffectModules, UpdateAllProperties()

### Community 1071 - "Entity (Community 1071)"
Cohesion: 0.52
Nodes (7): IArtifactReader.cs, IArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, IArtifactReader, GetArtifactLoots(), GetArtifactInfo()

### Community 1123 - "Entity (Community 1123)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Player.cs, SendMessageToPlayers(), GetPlayerOrThrow(), Perpetuum.Zones, GetCharacters(), GetPlayer(), ToPlayerOrGetOwnerPlayer()

### Community 1122 - "Entity (Community 1122)"
Cohesion: 0.52
Nodes (7): ZoneStorage.cs, ZoneStorage.cs, return(), Perpetuum.Zones, GetNameByZoneId(), ZoneStorage, Get()

### Community 979 - "Entity (Community 979)"
Cohesion: 0.29
Nodes (7): GameTimeService.cs, Subscribe(), Update(), if(), OnSubscribe(), Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 980 - "Entity (Community 980)"
Cohesion: 0.52
Nodes (7): IHighScoreService.cs, IHighScoreService.cs, GetCharacterHighScores(), Perpetuum.Services.HighScores, UpdateHighScore(), IHighScoreService, GetHighScores()

### Community 928 - "Entity (Community 928)"
Cohesion: 0.52
Nodes (7): AddNpcLootRowWindow.xaml.cs, AddNpcLootRowWindow.xaml.cs, OnAddClick(), AddNpcLootRowWindow(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick()

### Community 927 - "Entity (Community 927)"
Cohesion: 0.52
Nodes (7): ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter.cs, ZoneSetReinforceCounter, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), using()

### Community 926 - "Entity (Community 926)"
Cohesion: 0.52
Nodes (7): IGangInviteService.cs, IGangInviteService.cs, RemoveInvite(), IGangInviteService, Perpetuum.Groups.Gangs, AddInvite(), GetInvites()

### Community 1055 - "Entity (Community 1055)"
Cohesion: 0.29
Nodes (7): NormalFlock.cs, ModifyRespawnMultiplier(), CreateMemberInZone(), Log(), if(), RespawnAllDeadNpcs(), NormalFlock()

### Community 1054 - "Entity (Community 1054)"
Cohesion: 0.52
Nodes (7): INpcPresence.cs, INpcPresence.cs, Perpetuum.Zones.NpcSystem, SetActivePresence(), IsActivePresence(), INpcPresence, DeactivatePresence()

### Community 919 - "Entity (Community 919)"
Cohesion: 0.29
Nodes (7): CorporationDocument.cs, CorporationDocument(), foreach(), if(), DeleteAllRegistered(), CorporationDocumentConfig(), ToDictionary()

### Community 920 - "Entity (Community 920)"
Cohesion: 0.52
Nodes (7): CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogEventFormatter.cs, CorporationTransactionLogger, Perpetuum.Groups.Corporations, if(), values(), BuildCommand()

### Community 914 - "Entity (Community 914)"
Cohesion: 0.29
Nodes (7): UpnpSearcher.cs, UpnpSearcher(), if(), foreach(), Discover(), Exception(), catch()

### Community 913 - "Entity (Community 913)"
Cohesion: 0.52
Nodes (7): GangInvite.cs, GangInvite.cs, PerpetuumException(), HandleRequest(), GangInvite(), Perpetuum.RequestHandlers.Gangs, if()

### Community 1043 - "Entity (Community 1043)"
Cohesion: 0.52
Nodes (7): ProductionRemoveFacility.cs, ProductionRemoveFacility.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionRemoveFacility(), if()

### Community 911 - "Entity (Community 911)"
Cohesion: 0.52
Nodes (7): FittingPresetSave.cs, FittingPresetSave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.FittingPreset, SendAllPresetsToCharacter(), FittingPresetSave()

### Community 910 - "Entity (Community 910)"
Cohesion: 0.52
Nodes (7): FittingPresetDelete.cs, FittingPresetDelete.cs, FittingPresetDelete, using(), Perpetuum.RequestHandlers.FittingPreset, HandleRequest(), SendAllPresetsToCharacter()

### Community 1098 - "Entity (Community 1098)"
Cohesion: 0.52
Nodes (7): ItemShopList.cs, ItemShopList.cs, PerpetuumException(), Perpetuum.RequestHandlers, ItemShopList(), if(), HandleRequest()

### Community 1099 - "Entity (Community 1099)"
Cohesion: 0.29
Nodes (7): HomingAI.cs, ToHomeAI(), Update(), Enter(), ToAggressorAI(), FillModuleActivators(), Perpetuum.Zones.NpcSystem.AI

### Community 1092 - "Entity (Community 1092)"
Cohesion: 0.29
Nodes (7): SeasonObjectiveRow.cs, OnTargetDefinitionIdChanged(), InitializeMaterialLists(), OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged(), OnActivityTypeChanged(), Perpetuum.AdminTool.Seasons

### Community 1091 - "Entity (Community 1091)"
Cohesion: 0.52
Nodes (7): ExportScriptViewModel.cs, ExportScriptViewModel.cs, Perpetuum.AdminTool.Export, SaveAs(), ExportScriptViewModel(), CopyToClipboard(), if()

### Community 1088 - "Entity (Community 1088)"
Cohesion: 0.57
Nodes (7): FieldContainerCapsule.cs, FieldContainerCapsule.cs, FieldContainerCapsule.cs, CreateDeployableItem(), FieldContainerCapsule(), Perpetuum.Services.Looting, Perpetuum.Zones.LootContainers

### Community 1089 - "Entity (Community 1089)"
Cohesion: 0.29
Nodes (7): ProximityProbe.cs, GetNoticedUnits(), AcceptVisitor(), OnUnitsFound(), ProximityProbe, Perpetuum.Zones.ProximityProbes, UpdatePlayerVisibility()

### Community 1103 - "Entity (Community 1103)"
Cohesion: 0.29
Nodes (7): HarvestLogHandler.cs, EnqueueHarvestLog(), Factory(), Perpetuum.Zones, while(), Update(), HarvestLogEntry

### Community 1100 - "Entity (Community 1100)"
Cohesion: 0.29
Nodes (7): LandMine.cs, GetThis(), if(), CheckDeploymentAndThrow(), UpdateVisibility(), IsDetected(), OnDead()

### Community 1112 - "Entity (Community 1112)"
Cohesion: 0.29
Nodes (7): ChannelManager.cs, UpdateChannel(), if(), LeaveChannel(), DiscordIntegrationMessage(), ChannelManager(), foreach()

### Community 1111 - "Entity (Community 1111)"
Cohesion: 0.52
Nodes (7): PollAnswer.cs, PollAnswer.cs, PollAnswer, Perpetuum.RequestHandlers, using(), if(), HandleRequest()

### Community 915 - "Entity (Community 915)"
Cohesion: 0.52
Nodes (7): PackageRow.cs, PackageRow.cs, OnPropertyChanged(), OnNameChanged(), Perpetuum.AdminTool.Packages, OnSeasonCountChanged(), OnItemCountChanged()

### Community 1124 - "Entity (Community 1124)"
Cohesion: 0.52
Nodes (7): ISearcher.cs, ISearcher.cs, ISearcher, Open.Nat.Discovery, Receive(), Search(), AnalyseReceivedResponse()

### Community 1125 - "Entity (Community 1125)"
Cohesion: 0.52
Nodes (7): HunterRemoteControllerModule.cs, HunterRemoteControllerModule.cs, AddProperty(), Perpetuum.Modules, SetupEffect(), HunterRemoteControllerModule(), CreateAndConfigureRcu()

### Community 1118 - "Entity (Community 1118)"
Cohesion: 0.52
Nodes (7): ArmorHardenerModule.cs, ArmorHardenerModule.cs, AcceptVisitor(), if(), SetupEffect(), ArmorHardenerModule, Perpetuum.Modules.EffectModules

### Community 1117 - "Entity (Community 1117)"
Cohesion: 0.29
Nodes (7): MiningLogHandler.cs, while(), Update(), Factory(), EnqueueMiningLog(), MiningLogEntry, Perpetuum.Zones

### Community 1052 - "Entity (Community 1052)"
Cohesion: 0.29
Nodes (7): DirectPresence.cs, CreateFlockConfigurationBuilder(), DirectPresence(), _flockConfigurationBuilderFactory(), LoadFlocks(), for(), Perpetuum.Zones.NpcSystem.Presences

### Community 1051 - "Entity (Community 1051)"
Cohesion: 0.29
Nodes (7): MineralExtractor.cs, VisitOreLayer(), while(), VisitLiquidLayer(), VisitGravelLayer(), CompareTo(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 870 - "Entity (Community 870)"
Cohesion: 0.52
Nodes (7): FileSystemExtensions.cs, FileSystemExtensions.cs, ReadLayerAsByteArray(), CreatePath(), CreateLayerPath(), MoveLayerFile(), Perpetuum.IO

### Community 1015 - "Entity (Community 1015)"
Cohesion: 0.29
Nodes (7): NpcReinforcementSpawner.cs, SpreadAggro(), if(), foreach(), CleanupAllAttackers(), NpcReinforcementSpawner(), UpdateAggro()

### Community 1014 - "Entity (Community 1014)"
Cohesion: 0.52
Nodes (7): CharactersRegisterHelper.cs, CharactersRegisterHelper.cs, ReloadRegistration(), Perpetuum.Zones.PBS, GetRegisteredCharacters(), GetMaxRegisteredCount(), CharactersRegisterHelper()

### Community 1028 - "Entity (Community 1028)"
Cohesion: 0.52
Nodes (7): BodyPullThreatHelper.cs, BodyPullThreatHelper.cs, if(), ProcessNpcThreats(), BodyPullThreatHelper(), Perpetuum.Zones.NpcSystem.AI, Visit()

### Community 995 - "Entity (Community 995)"
Cohesion: 0.29
Nodes (7): NpcSpawnEventHandler.cs, ExpireWave(), DoBeams(), DoSpawning(), CheckReinforcements(), OnSpawning(), if()

### Community 994 - "Entity (Community 994)"
Cohesion: 0.29
Nodes (7): PseudoThreatManager.cs, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging, Update(), if(), AwardPseudoThreats(), AddOrRefreshExisting()

### Community 875 - "Entity (Community 875)"
Cohesion: 0.52
Nodes (7): CharacterCheckNick.cs, CharacterCheckNick.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterCheckNick(), catch(), if()

### Community 874 - "Entity (Community 874)"
Cohesion: 0.52
Nodes (7): BaseListFacilities.cs, BaseListFacilities.cs, BaseListFacilities(), if(), Perpetuum.RequestHandlers, HandleRequest(), switch()

### Community 993 - "Entity (Community 993)"
Cohesion: 0.29
Nodes (7): GangInviteService.cs, GetInvites(), OnGangDisbanded(), Perpetuum.Groups.Gangs, foreach(), Stop(), RemoveInvite()

### Community 1031 - "Entity (Community 1031)"
Cohesion: 0.52
Nodes (7): CompositeArtifactGenerator.cs, CompositeArtifactGenerator.cs, CompositeArtifactGenerator(), AddGenerator(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach()

### Community 1030 - "Entity (Community 1030)"
Cohesion: 0.52
Nodes (7): ArenaRelic.cs, ArenaRelic.cs, SetAlive(), ArenaRelic, if(), Perpetuum.Services.Relics.Relics, PopRelic()

### Community 886 - "Entity (Community 886)"
Cohesion: 0.52
Nodes (7): CharacterGetProfiles.cs, CharacterGetProfiles.cs, HandleRequest(), CharacterGetProfiles(), foreach(), Perpetuum.RequestHandlers.Characters, if()

### Community 885 - "Entity (Community 885)"
Cohesion: 0.52
Nodes (7): NpcSetSafeSpawnPoint.cs, NpcSetSafeSpawnPoint.cs, SendSafeSpawnPoints(), NpcSetSafeSpawnPoint, using(), Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest()

### Community 950 - "Entity (Community 950)"
Cohesion: 0.52
Nodes (7): NpcBossInfoBuilder.cs, NpcBossInfoBuilder.cs, GetBossInfoByFlockID(), CreateBossInfoFromDB(), Perpetuum.Zones.NpcSystem, if(), NpcBossInfoBuilder()

### Community 949 - "Entity (Community 949)"
Cohesion: 0.29
Nodes (7): RandomSpawningExpiringPresence.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, OnPresenceExpired(), foreach(), if(), OnUpdate(), OnSpawned()

### Community 1082 - "Entity (Community 1082)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.cs, LayerFileIO(), for(), CreateTerrainDataFilename(), foreach(), if(), while()

### Community 1073 - "Entity (Community 1073)"
Cohesion: 0.52
Nodes (7): TeleportVisitor.cs, TeleportVisitor.cs, Perpetuum.Zones.Teleporting, VisitMobileStrongholdTeleport(), VisitTeleport(), VisitMobileWorldTeleport(), VisitMobileTeleport()

### Community 1074 - "Entity (Community 1074)"
Cohesion: 0.52
Nodes (7): TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper.cs, TeleportWorldTargetHelper(), GetWorldTargets(), if(), Perpetuum.Zones.Teleporting, foreach()

### Community 889 - "Entity (Community 889)"
Cohesion: 0.52
Nodes (7): CharacterRename.cs, CharacterRename.cs, PerpetuumException(), if(), HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterRename()

### Community 888 - "Entity (Community 888)"
Cohesion: 0.29
Nodes (7): ArmorRepairModule.cs, ArmorRepairerBaseModule(), AcceptVisitor(), ArmorRepairModule(), AddProperty(), UpdateProperty(), Perpetuum.Modules

### Community 883 - "Entity (Community 883)"
Cohesion: 0.52
Nodes (7): ProximityProbeRemove.cs, ProximityProbeRemove.cs, using(), Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), ProximityProbeRemove

### Community 882 - "Entity (Community 882)"
Cohesion: 0.52
Nodes (7): LoginWindow.xaml.cs, LoginWindow.xaml.cs, PwdBox_PasswordChanged(), LoginWindow(), InitializeComponent(), if(), Perpetuum.AdminTool.Views

### Community 890 - "Entity (Community 890)"
Cohesion: 0.52
Nodes (7): NpcDeleteSafeSpawnPoint.cs, NpcDeleteSafeSpawnPoint.cs, HandleRequest(), SendSafeSpawnPoints(), using(), NpcDeleteSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints

### Community 1020 - "Entity (Community 1020)"
Cohesion: 0.52
Nodes (7): GangInviteServiceExtensions.cs, GangInviteServiceExtensions.cs, foreach(), Perpetuum.Groups.Gangs, if(), RemoveInvitesByGang(), GetInvite()

### Community 1018 - "Entity (Community 1018)"
Cohesion: 0.29
Nodes (7): EventListenerService.cs, PublishMessage(), if(), catch(), EventListenerService(), NotifyListeners(), lock()

### Community 1019 - "Entity (Community 1019)"
Cohesion: 0.52
Nodes (7): FirearmWeaponModule.cs, FirearmWeaponModule.cs, Perpetuum.Modules.Weapons, GetDamageBuilder(), FirearmWeaponModule(), CheckAccuracy(), AddProperty()

### Community 948 - "Entity (Community 948)"
Cohesion: 0.52
Nodes (7): NewTemplateWindow.xaml.cs, NewTemplateWindow.xaml.cs, OnCancelClick(), NewTemplateWindow(), OnCreateClick(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 957 - "Entity (Community 957)"
Cohesion: 0.52
Nodes (7): GetDefinitionConfigUnits.cs, GetDefinitionConfigUnits.cs, GetDefinitionConfigDict(), HandleRequest(), return(), GetDefinitionConfigUnits(), Perpetuum.RequestHandlers

### Community 1002 - "Entity (Community 1002)"
Cohesion: 0.52
Nodes (7): CachedTechTreeService.cs, CachedTechTreeService.cs, CachedTechTreeService(), Perpetuum.Services.TechTree, AddInfoToDictionary(), GetUnlockedNodes(), NodeUnlocked()

### Community 876 - "Entity (Community 876)"
Cohesion: 0.29
Nodes (7): PackagesViewModel.cs, foreach(), catch(), RefreshFilter(), RebuildPickItems(), if(), OnPropertyChanged()

### Community 864 - "Entity (Community 864)"
Cohesion: 0.52
Nodes (7): ForceDock.cs, ForceDock.cs, ForceDockAdmin(), ForceDock, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 863 - "Entity (Community 863)"
Cohesion: 0.29
Nodes (7): ResearchPanelViewModel.cs, RemoveTechTreeRow(), RemoveResearchCost(), RemoveEnablerExtension(), if(), HasDuplicatePointTypes(), foreach()

### Community 1079 - "Entity (Community 1079)"
Cohesion: 0.29
Nodes (7): TeleportDescriptionBuilder.cs, TeleportDescriptionBuilder(), SetSourceTeleport(), SetTargetZone(), SetTargetTeleport(), SetSourceZone(), SetType()

### Community 1078 - "Entity (Community 1078)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitRepository.cs, DefaultZoneUnitRepository.cs, Update(), Insert(), DefaultZoneUnitRepository(), Delete(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1075 - "Entity (Community 1075)"
Cohesion: 0.52
Nodes (7): ProductionLineSetRounds.cs, ProductionLineSetRounds.cs, ProductionLineSetRounds(), Perpetuum.RequestHandlers.Production, HandleRequest(), if(), using()

### Community 1053 - "Entity (Community 1053)"
Cohesion: 0.52
Nodes (7): Teleport.cs, Teleport.cs, if(), ToDictionary(), AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions()

### Community 947 - "Entity (Community 947)"
Cohesion: 0.52
Nodes (7): ZoneForceDeconstruct.cs, ZoneForceDeconstruct.cs, if(), ZoneForceDeconstruct, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1085 - "Entity (Community 1085)"
Cohesion: 0.29
Nodes (7): BeamBuilder.cs, WithSourcePosition(), WithPosition(), WithDuration(), BeamBuilder(), if(), WithTargetPosition()

### Community 1084 - "Entity (Community 1084)"
Cohesion: 0.52
Nodes (7): MarketFlush.cs, MarketFlush.cs, using(), MarketFlush(), Perpetuum.RequestHandlers.Markets, HandleRequest(), foreach()

### Community 939 - "Entity (Community 939)"
Cohesion: 0.29
Nodes (7): NpcReinforcements.cs, Perpetuum.Zones.NpcSystem.Reinforcements, ToString(), if(), GetActivePresence(), HasActivePresence(), GetAllActivePresences()

### Community 940 - "Entity (Community 940)"
Cohesion: 0.29
Nodes (7): ZoneTerraformTest.cs, FillBufferWithCurrentAltitude(), ExecuteTerraforming(), DisplaySlopesFromBuffer(), CalculateBufferOffset(), return(), if()

### Community 932 - "Entity (Community 932)"
Cohesion: 0.52
Nodes (7): BaseGetMyItems.cs, BaseGetMyItems.cs, PerpetuumException(), HandleRequest(), if(), BaseGetMyItems(), Perpetuum.RequestHandlers

### Community 931 - "Entity (Community 931)"
Cohesion: 0.52
Nodes (7): AddKeyWindow.xaml.cs, AddKeyWindow.xaml.cs, Perpetuum.AdminTool.Views, OnCancelClick(), OnAddClick(), AddKeyWindow(), InitializeComponent()

### Community 912 - "Entity (Community 912)"
Cohesion: 0.52
Nodes (7): Message.cs, Message.cs, Perpetuum, ToBytes(), Parse(), ToString(), Message()

### Community 1056 - "Entity (Community 1056)"
Cohesion: 0.29
Nodes (7): SparkHelper.cs, UnlockSpark(), CreateSparksListMessage(), if(), SparkHelper(), SetSparkState(), CreateUnlockedSparkFromRecord()

### Community 964 - "Entity (Community 964)"
Cohesion: 0.52
Nodes (7): ForceFactionStandings.cs, ForceFactionStandings.cs, using(), ForceFactionStandings(), HandleRequest(), foreach(), Perpetuum.RequestHandlers.Standings

### Community 963 - "Entity (Community 963)"
Cohesion: 0.52
Nodes (7): Factory.cs, Factory.cs, RegisterCreator(), Factory, if(), Perpetuum, TryCreate()

### Community 855 - "Entity (Community 855)"
Cohesion: 0.29
Nodes (7): AnonymousEnlistmentNotification.cs, Prepare(), Commit(), _onCommit(), InDoubt(), Perpetuum.Data, Rollback()

### Community 1042 - "Entity (Community 1042)"
Cohesion: 0.52
Nodes (7): RandomResearchKit.cs, RandomResearchKit.cs, Perpetuum.Services.ProductionEngine.ResearchKits, GetCalibrationDefaults(), IsMatchingWithItem(), if(), RandomResearchKit()

### Community 1041 - "Entity (Community 1041)"
Cohesion: 0.29
Nodes (7): MissionProcessorStartMission.cs, TriggeredMissionStart(), SelectAndStartRandomMission(), SelectAndStartConfigMission(), GetFinishedAndLastMissions(), if(), PerpetuumException()

### Community 867 - "Entity (Community 867)"
Cohesion: 0.52
Nodes (7): PBSRenameNode.cs, PBSRenameNode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, if(), PBSRenameNode, using()

### Community 866 - "Entity (Community 866)"
Cohesion: 0.52
Nodes (7): InvulnerableEffect.cs, InvulnerableEffect.cs, InvulnerableEffect, OnTick(), if(), Perpetuum.Zones.Effects, OnRemoved()

### Community 1016 - "Entity (Community 1016)"
Cohesion: 0.52
Nodes (7): TransportAssignmentTake.cs, TransportAssignmentTake.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentTake, using(), TakeTransportAssignment(), HandleRequest()

### Community 1017 - "Entity (Community 1017)"
Cohesion: 0.52
Nodes (7): LockFree.cs, LockFree.cs, if(), Update(), Perpetuum.Threading, while(), fixed()

### Community 1012 - "Entity (Community 1012)"
Cohesion: 0.29
Nodes (7): ConstructionAmmoHelpers.cs, Perpetuum.Zones.PBS, ComputeAmountOnDeconstruct(), GetByTargetDefinition(), ComputeAmountOnDead(), GetConstructionAmmoLootOnDeconstruct(), GetConstructionAmmoLootOnDead()

### Community 1011 - "Entity (Community 1011)"
Cohesion: 0.52
Nodes (7): TechTreeResearch.cs, TechTreeResearch.cs, Perpetuum.RequestHandlers.TechTree, TechTreeResearch, using(), HandleRequest(), foreach()

### Community 898 - "Entity (Community 898)"
Cohesion: 0.52
Nodes (7): KioskInfo.cs, KioskInfo.cs, if(), KioskInfo, PerpetuumException(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 897 - "Entity (Community 897)"
Cohesion: 0.29
Nodes (7): RobotTemplateSlotViewModel.cs, CategoryFlagsMask(), RobotTemplateSlotViewModel(), OnModuleDefinitionChanged(), while(), Perpetuum.AdminTool.ViewModels, PopulateModulePicks()

### Community 959 - "Entity (Community 959)"
Cohesion: 0.29
Nodes (7): EquipAmmo.cs, CheckActiveModules(), CheckFieldTerminalRange(), CheckContainerType(), CheckPvpState(), Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState()

### Community 958 - "Entity (Community 958)"
Cohesion: 0.29
Nodes (7): GetRobotInfo.cs, using(), Perpetuum.RequestHandlers, HandleRequest(), foreach(), TryGetRobotFromZone(), switch()

### Community 1035 - "Entity (Community 1035)"
Cohesion: 0.52
Nodes (7): GoodiePack.cs, GoodiePack.cs, if(), GoodiePack, for(), ToDictionary(), Perpetuum.Services.Relay

### Community 1034 - "Entity (Community 1034)"
Cohesion: 0.52
Nodes (7): AccountGet.cs, AccountGet.cs, if(), Perpetuum.RequestHandlers.AdminTools, PerpetuumException(), AccountGet(), HandleRequest()

### Community 966 - "Entity (Community 966)"
Cohesion: 0.52
Nodes (7): IEnvironmentHandler.cs, IEnvironmentHandler.cs, SampleEnvironment(), IEnvironmentHandler, ListEnvironmentDescriptions(), Perpetuum.Zones.Environments, CollectEnvironmentFromPosition()

### Community 978 - "Entity (Community 978)"
Cohesion: 0.52
Nodes (7): IThreatManager.cs, IThreatManager.cs, Contains(), Clear(), IThreatManager, Remove(), Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 1024 - "Entity (Community 1024)"
Cohesion: 0.29
Nodes (7): FlockConfigurationBuilder.cs, Factory(), action(), FromDictionary(), Perpetuum.Zones.NpcSystem.Flocks, WithIDGenerator(), SetHomeRange()

### Community 1023 - "Entity (Community 1023)"
Cohesion: 0.29
Nodes (7): Logger.cs, DebugWarning(), Exception(), DebugInfo(), Error(), Perpetuum.Log, Logger()

### Community 945 - "Entity (Community 945)"
Cohesion: 0.52
Nodes (7): RemoveAmmo.cs, RemoveAmmo.cs, Perpetuum.RequestHandlers, if(), HandleRequest(), RemoveAmmo(), using()

### Community 1008 - "Entity (Community 1008)"
Cohesion: 0.29
Nodes (7): PBSReactor.cs, GetDebugInfo(), CoreFromEnergyWell(), FeedWithItems(), Perpetuum.Zones.PBS.Reactors, ToDictionary(), PBSActiveObjectAction()

### Community 951 - "Entity (Community 951)"
Cohesion: 0.52
Nodes (7): ZoneDrawDecorEnvByDef.cs, ZoneDrawDecorEnvByDef.cs, Perpetuum.RequestHandlers.Zone, ZoneDrawDecorEnvByDef, catch(), HandleRequest(), foreach()

### Community 941 - "Entity (Community 941)"
Cohesion: 0.52
Nodes (7): RandomFlockSelector.cs, RandomFlockSelector.cs, RandomFlockSelector(), foreach(), if(), Perpetuum.Zones.NpcSystem.Presences, SelectRandomFlockByPresence()

### Community 1115 - "Entity (Community 1115)"
Cohesion: 0.52
Nodes (7): DistanceConstants.cs, DistanceConstants.cs, Perpetuum.Zones, if(), GetEnumDictionary(), DistanceConstants, foreach()

### Community 1009 - "Entity (Community 1009)"
Cohesion: 0.29
Nodes (7): TimeSpanExtensions.cs, Divide(), Average(), Min(), Max(), DivideTicks(), Perpetuum

### Community 930 - "Entity (Community 930)"
Cohesion: 0.52
Nodes (7): ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma.cs, ZoneRestoreOriginalGamma, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone, for()

### Community 918 - "Entity (Community 918)"
Cohesion: 0.52
Nodes (7): ZoneDrawBlockingByDefinition.cs, ZoneDrawBlockingByDefinition.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), foreach(), ZoneDrawBlockingByDefinition()

### Community 884 - "Entity (Community 884)"
Cohesion: 0.52
Nodes (7): NpcAddSafeSpawnPoint.cs, NpcAddSafeSpawnPoint.cs, HandleRequest(), NpcAddSafeSpawnPoint, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, AddSafeSpawnPoint(), using()

### Community 1013 - "Entity (Community 1013)"
Cohesion: 0.29
Nodes (7): PBSArmorRepairerNode.cs, EnergyStateFactory(), if(), PBSArmorRepairerNode(), foreach(), WarmUpEnergyState(), ActiveEnergyState()

### Community 901 - "Entity (Community 901)"
Cohesion: 0.52
Nodes (7): ServerWideEpBooster.cs, ServerWideEpBooster.cs, ServerWideEpBooster, Activate(), AddProperty(), Initialize(), Perpetuum.Items

### Community 900 - "Entity (Community 900)"
Cohesion: 0.29
Nodes (7): FlockConfigurationRepository.cs, if(), GetAll(), FlockConfigurationRepository(), cast(), Delete(), GetAllByPresence()

### Community 923 - "Entity (Community 923)"
Cohesion: 0.52
Nodes (7): EntityDefaultOptions.cs, EntityDefaultOptions.cs, ToGenxyString(), EntityDefaultOptions(), Position(), return(), Perpetuum.EntityFramework

### Community 922 - "Entity (Community 922)"
Cohesion: 0.52
Nodes (7): NewEntityWindow.xaml.cs, NewEntityWindow.xaml.cs, OnCreateClick(), Perpetuum.AdminTool.Views, InitializeComponent(), NewEntityWindow(), OnCancelClick()

### Community 873 - "Entity (Community 873)"
Cohesion: 0.29
Nodes (7): ItemPacker.cs, Perpetuum.Items, ItemPacker, if(), Pack(), foreach(), PerpetuumException()

### Community 1032 - "Entity (Community 1032)"
Cohesion: 0.29
Nodes (7): RiftManager.cs, Update(), OnRiftRemovedFromZone(), Perpetuum.Services.RiftSystem, if(), RiftSpawnPositionFinder(), while()

### Community 1116 - "Entity (Community 1116)"
Cohesion: 0.52
Nodes (7): MissionFlush.cs, MissionFlush.cs, HandleRequest(), foreach(), using(), MissionFlush(), Perpetuum.RequestHandlers.Missions

### Community 984 - "Entity (Community 984)"
Cohesion: 0.29
Nodes (7): IState.cs, Create(), _onUpdate(), _onExit(), Perpetuum.StateMachines, _onEnter(), IState

### Community 921 - "Entity (Community 921)"
Cohesion: 0.52
Nodes (7): EnvironmentDiscoveryTests.cs, EnvironmentDiscoveryTests.cs, The_connection_string_comes_from_perpetuum_ini(), Writes_are_disabled_unless_explicitly_allowed(), The_database_accepts_a_connection(), Perpetuum.Tests.Integration.Infrastructure, EnvironmentDiscoveryTests

### Community 1022 - "Entity (Community 1022)"
Cohesion: 0.52
Nodes (7): ConfirmSqlWindow.xaml.cs, ConfirmSqlWindow.xaml.cs, Perpetuum.AdminTool.Views, ConfirmSqlWindow(), OnConfirmClick(), OnCancelClick(), InitializeComponent()

### Community 1021 - "Entity (Community 1021)"
Cohesion: 0.29
Nodes (7): GangRepository.cs, PerpetuumException(), NotImplementedException(), InsertMember(), foreach(), GangRepository(), if()

### Community 988 - "Entity (Community 988)"
Cohesion: 0.29
Nodes (7): CorporationApplication.cs, InsertToDb(), DeleteFromDb(), Convert(), Converter, GetAllByCharacter(), Perpetuum.Groups.Corporations.Applications

### Community 1069 - "Entity (Community 1069)"
Cohesion: 0.52
Nodes (7): ProductionInsuranceBuy.cs, ProductionInsuranceBuy.cs, if(), using(), Perpetuum.RequestHandlers.Production, ProductionInsuranceBuy(), HandleRequest()

### Community 1070 - "Entity (Community 1070)"
Cohesion: 0.52
Nodes (7): GetMyKillReports.cs, GetMyKillReports.cs, return(), switch(), Perpetuum.RequestHandlers, GetMyKillReports, HandleRequest()

### Community 1068 - "Entity (Community 1068)"
Cohesion: 0.29
Nodes (7): Module.cs, OnUpdateProperty(), if(), foreach(), AddProperty(), ApplyRobotPropertyModifiers(), Module()

### Community 1077 - "Entity (Community 1077)"
Cohesion: 0.52
Nodes (7): DefaultZoneUnitReader.cs, DefaultZoneUnitReader.cs, DefaultZoneUnitReader(), if(), foreach(), GetAll(), Perpetuum.Zones.ZoneEntityRepositories

### Community 1076 - "Entity (Community 1076)"
Cohesion: 0.29
Nodes (7): EnergyNeutralizerModule.cs, OnAction(), ModifyValueByReactorRadiation(), OnError(), Perpetuum.Modules, AcceptVisitor(), AddProperty()

### Community 896 - "Entity (Community 896)"
Cohesion: 0.52
Nodes (7): AutoMarketView.xaml.cs, AutoMarketView.xaml.cs, Perpetuum.AdminTool.Views, OnFirstLoaded(), AutoMarketView(), if(), InitializeComponent()

### Community 895 - "Entity (Community 895)"
Cohesion: 0.52
Nodes (7): CorporationDropRoles.cs, CorporationDropRoles.cs, using(), Perpetuum.RequestHandlers.Corporations, if(), CorporationDropRoles, HandleRequest()

### Community 989 - "Entity (Community 989)"
Cohesion: 0.29
Nodes (7): ItemShop.cs, CheckStanding(), UpdateGlobalPurchaseCount(), ItemShop(), if(), GetAll(), PerpetuumException()

### Community 929 - "Entity (Community 929)"
Cohesion: 0.52
Nodes (7): ZoneSetLayerWithBitMap.cs, ZoneSetLayerWithBitMap.cs, Perpetuum.RequestHandlers.Zone, if(), ZoneSetLayerWithBitMap(), using(), HandleRequest()

### Community 1010 - "Entity (Community 1010)"
Cohesion: 0.52
Nodes (7): CorporationHangarSetAccess.cs, CorporationHangarSetAccess.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, if(), using(), CorporationHangarSetAccess

### Community 1040 - "Entity (Community 1040)"
Cohesion: 0.52
Nodes (7): AccountConfirmEmail.cs, AccountConfirmEmail.cs, if(), HandleRequest(), PerpetuumException(), AccountConfirmEmail(), Perpetuum.RequestHandlers

### Community 1067 - "Entity (Community 1067)"
Cohesion: 0.52
Nodes (7): IProcess.cs, IProcess.cs, Perpetuum.Threading.Process, Stop(), Start(), Update(), IProcess

### Community 1065 - "Entity (Community 1065)"
Cohesion: 0.29
Nodes (7): PriceCalculator.cs, LoadPrices(), GetDefaultPrice(), Factory(), GetAveragePrice(), GetAverageWorldPriceByComponents(), Perpetuum.Items

### Community 946 - "Entity (Community 946)"
Cohesion: 0.52
Nodes (7): SeasonDetailView.xaml.cs, SeasonDetailView.xaml.cs, while(), InitializeComponent(), Perpetuum.AdminTool.Views, SeasonDetailView(), OnBackClick()

### Community 1087 - "Entity (Community 1087)"
Cohesion: 0.52
Nodes (7): IntrusionSAPGetItemInfo.cs, IntrusionSAPGetItemInfo.cs, Perpetuum.RequestHandlers.Intrusion, IntrusionSAPGetItemInfo, HandleRequest(), if(), PerpetuumException()

### Community 1121 - "Entity (Community 1121)"
Cohesion: 0.29
Nodes (7): ZoneExtensions.Environment.cs, CleanEnvironmentFromLayers(), DrawEnvironmentWithMirrorAndTurns(), foreach(), CleanEnvironmentWithMirrorAndTurns(), using(), if()

### Community 1095 - "Entity (Community 1095)"
Cohesion: 0.52
Nodes (7): TerrainLock.cs, TerrainLock.cs, Perpetuum.Zones.Locking.Locks, AcceptVisitor(), if(), Equals(), TerrainLock()

### Community 1050 - "Entity (Community 1050)"
Cohesion: 0.52
Nodes (7): CategoryFlagsPickerViewModel.cs, CategoryFlagsPickerViewModel.cs, MatchesFilter(), Perpetuum.AdminTool.ViewModels, OnFilterChanged(), if(), CategoryFlagsPickerViewModel()

### Community 970 - "Entity (Community 970)"
Cohesion: 0.52
Nodes (7): CombatPrimaryLockSelectionStrategyBuilder.cs, CombatPrimaryLockSelectionStrategyBuilder.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategySelector(), CombatPrimaryLockSelectionStrategyBuilder(), WithStrategy(), Build()

### Community 969 - "Entity (Community 969)"
Cohesion: 0.52
Nodes (7): ZoneNpcFlockSet.cs, ZoneNpcFlockSet.cs, Perpetuum.RequestHandlers.Zone, if(), HandleRequest(), PerpetuumException(), ZoneNpcFlockSet()

### Community 996 - "Entity (Community 996)"
Cohesion: 0.52
Nodes (7): AnonymousObserver.cs, AnonymousObserver.cs, _onCompleted(), _onError(), _onNext(), Perpetuum.Reactive, AnonymousObserver()

### Community 899 - "Entity (Community 899)"
Cohesion: 0.52
Nodes (7): ProductionInProgressCorporation.cs, ProductionInProgressCorporation.cs, ProductionInProgressCorporation(), if(), Perpetuum.RequestHandlers.Production, foreach(), HandleRequest()

### Community 1049 - "Entity (Community 1049)"
Cohesion: 0.52
Nodes (7): LevelTerraformingOperation.cs, LevelTerraformingOperation.cs, ProduceDirection(), Perpetuum.Zones.Terrains.Terraforming.Operations, LevelTerraformingOperation(), if(), AcceptVisitor()

### Community 1107 - "Entity (Community 1107)"
Cohesion: 0.29
Nodes (7): LargeHarvesterModule.cs, if(), DoHarvesting(), LargeHarvesterModule(), Perpetuum.Modules, catch(), CreateBeam()

### Community 1106 - "Entity (Community 1106)"
Cohesion: 0.52
Nodes (7): CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository.cs, CharacterFittingPresetRepository(), Insert(), Perpetuum.Robots.Fitting, Get(), GetAll()

### Community 1090 - "Entity (Community 1090)"
Cohesion: 0.52
Nodes (7): TeleportRepositoryExtensions.cs, TeleportRepositoryExtensions.cs, foreach(), if(), SelectMany(), Perpetuum.Zones.Teleporting, ToDictionary()

### Community 892 - "Entity (Community 892)"
Cohesion: 0.52
Nodes (7): CorporationDocumentOpen.cs, CorporationDocumentOpen.cs, CorporationDocumentOpen, Perpetuum.RequestHandlers.Corporations, HandleRequest(), if(), foreach()

### Community 848 - "Entity (Community 848)"
Cohesion: 0.52
Nodes (7): GangInviteInfo.cs, GangInviteInfo.cs, GangInviteInfo(), ForceRemove(), if(), Perpetuum.Groups.Gangs, Update()

### Community 907 - "Entity (Community 907)"
Cohesion: 0.52
Nodes (7): RespecToken.cs, RespecToken.cs, Perpetuum.Items, PerpetuumException(), Activate(), if(), RespecToken

### Community 906 - "Entity (Community 906)"
Cohesion: 0.52
Nodes (7): GenerateRandomPointsOnly.cs, GenerateRandomPointsOnly.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, GenerateRandomPointsOnly(), foreach(), PlaceOneType(), SendDrawFunctionFinished()

### Community 938 - "Entity (Community 938)"
Cohesion: 0.52
Nodes (7): RobotTemplateDelete.cs, RobotTemplateDelete.cs, SendRobotTemplateListWhenTransactionCompleted(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), RobotTemplateDelete()

### Community 1086 - "Entity (Community 1086)"
Cohesion: 0.52
Nodes (7): SelfDestructDetonation.cs, SelfDestructDetonation.cs, Arm(), Perpetuum.Zones.Effects, if(), IsArmed(), Detonate()

### Community 981 - "Entity (Community 981)"
Cohesion: 0.52
Nodes (7): IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector.cs, IndustrialPrimaryLockSelectionStrategySelector(), Create(), IndustrialPrimaryLockSelectionStrategyBuilder(), TryUseStrategy(), Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 1066 - "Entity (Community 1066)"
Cohesion: 0.52
Nodes (7): PresenceFlocksViewModel.cs, PresenceFlocksViewModel.cs, ReloadAsync(), Perpetuum.AdminTool.ViewModels, PresenceFlocksViewModel(), foreach(), catch()

### Community 972 - "Entity (Community 972)"
Cohesion: 0.52
Nodes (7): DatabaseFixture.cs, DatabaseFixture.cs, if(), InvalidOperationException(), Perpetuum.Tests.Integration.Infrastructure, OpenConnection(), DatabaseFixture()

### Community 971 - "Entity (Community 971)"
Cohesion: 0.29
Nodes (7): LazyDictionary.cs, Perpetuum.Collections, TryGetValue(), Clear(), Contains(), CopyTo(), ContainsKey()

### Community 1038 - "Entity (Community 1038)"
Cohesion: 0.29
Nodes (7): AbstractRelic.cs, using(), PopRelic(), incrementLifeSpan(), if(), SetLoots(), SetAlive()

### Community 1039 - "Entity (Community 1039)"
Cohesion: 0.52
Nodes (7): MissionResolveInfo.cs, MissionResolveInfo.cs, MissionResolveInfo, Perpetuum.Services.MissionEngine.Missions, if(), FromRecord(), InsertToDb()

### Community 862 - "Entity (Community 862)"
Cohesion: 0.29
Nodes (7): EscortCombatDroneAI.cs, Update(), ToGuardCombatDroneAI(), ToRetreatCombatDroneAI(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, Enter(), ToAttackCombatDroneAI()

### Community 887 - "Entity (Community 887)"
Cohesion: 0.52
Nodes (7): NpcPlaceSafeSpawnPoint.cs, NpcPlaceSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, HandleRequest(), NpcPlaceSafeSpawnPoint, AddSafeSpawnPoint(), using()

### Community 1037 - "Entity (Community 1037)"
Cohesion: 0.52
Nodes (7): AccountBan.cs, AccountBan.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException(), if(), AccountBan()

### Community 851 - "Entity (Community 851)"
Cohesion: 0.52
Nodes (7): FieldTerminalInfo.cs, FieldTerminalInfo.cs, PerpetuumException(), if(), HandleRequest(), FieldTerminalInfo, Perpetuum.RequestHandlers.Zone

### Community 1029 - "Entity (Community 1029)"
Cohesion: 0.52
Nodes (7): ISparkTeleportRepository.cs, ISparkTeleportRepository.cs, ISparkTeleportRepository, GetCommon(), Perpetuum.Services.Sparks.Teleports, GetAllByDockingBase(), GetAllByCharacter()

### Community 1033 - "Entity (Community 1033)"
Cohesion: 0.52
Nodes (7): AccountOpenCreate.cs, AccountOpenCreate.cs, AccountOpenCreate(), Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException(), if()

### Community 1036 - "Entity (Community 1036)"
Cohesion: 0.52
Nodes (7): EntityAttributeFlags.cs, EntityAttributeFlags.cs, EntityAttributeFlags(), HasFlag(), SetFlag(), return(), Perpetuum.ExportedTypes

### Community 1096 - "Entity (Community 1096)"
Cohesion: 0.52
Nodes (7): MarketGetDefinitionAveragePrice.cs, MarketGetDefinitionAveragePrice.cs, HandleRequest(), PerpetuumException(), Perpetuum.RequestHandlers.Markets, MarketGetDefinitionAveragePrice(), if()

### Community 1097 - "Entity (Community 1097)"
Cohesion: 0.29
Nodes (7): LineOfSight.cs, LineOfSight(), for(), GetAltitude(), Perpetuum.Zones, LOSResult, CylinderIntersection()

### Community 861 - "Entity (Community 861)"
Cohesion: 0.52
Nodes (7): ChangeQueue.cs, ChangeQueue.cs, Add(), AddNewEntityName(), Clear(), Perpetuum.AdminTool.Editing, ChangeQueue

### Community 865 - "Entity (Community 865)"
Cohesion: 0.52
Nodes (7): ZoneDecorSet.cs, ZoneDecorSet.cs, ZoneDecorSet, PerpetuumException(), HandleRequest(), Perpetuum.RequestHandlers.Zone, if()

### Community 891 - "Entity (Community 891)"
Cohesion: 0.29
Nodes (7): DateTimeRange.cs, IsBetween(), return(), Perpetuum, GetHashCode(), ToString(), FromDelta()

### Community 852 - "Entity (Community 852)"
Cohesion: 0.52
Nodes (7): IDGenerator.cs, IDGenerator.cs, CreateIntIDGenerator(), IntIDGenerator(), CreateLongIDGenerator(), Perpetuum.IDGenerators, LongIDGenerator()

### Community 965 - "Entity (Community 965)"
Cohesion: 0.29
Nodes (7): ExpiringPBSDockingBase.cs, OnFirst(), SendMailStatusAsync(), if(), ExpiringPBSDockingBase(), using(), BuildStatusMessage()

### Community 1083 - "Entity (Community 1083)"
Cohesion: 0.52
Nodes (7): ITeleportDescriptionRepository.cs, ITeleportDescriptionRepository.cs, UpdateActive(), Perpetuum.Zones.Teleporting, Insert(), GetAll(), ITeleportDescriptionRepository

### Community 1110 - "Entity (Community 1110)"
Cohesion: 0.52
Nodes (7): MissionReset.cs, MissionReset.cs, HandleRequest(), MissionReset(), Perpetuum.RequestHandlers.Missions, using(), if()

### Community 999 - "Entity (Community 999)"
Cohesion: 0.52
Nodes (7): TechTreeInfoService.cs, TechTreeInfoService.cs, GetGroupInfos(), TechTreeInfoService, Perpetuum.Services.TechTree, GetPrices(), GetNodes()

### Community 925 - "Entity (Community 925)"
Cohesion: 0.52
Nodes (7): AttributeFlagsPickerWindow.xaml.cs, AttributeFlagsPickerWindow.xaml.cs, OnOkClick(), InitializeComponent(), Perpetuum.AdminTool.Views, OnCancelClick(), AttributeFlagsPickerWindow()

### Community 924 - "Entity (Community 924)"
Cohesion: 0.52
Nodes (7): EconomyNicFlowView.xaml.cs, EconomyNicFlowView.xaml.cs, InitializeComponent(), EconomyNicFlowView(), OnFirstLoaded(), Perpetuum.AdminTool.Views, await()

### Community 977 - "Entity (Community 977)"
Cohesion: 0.52
Nodes (7): PBSSetStandingLimit.cs, PBSSetStandingLimit.cs, using(), PBSSetStandingLimit, if(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 1338 - "Entity (Community 1338)"
Cohesion: 0.60
Nodes (6): MassMail.cs, MassMail.cs, ToDetailedDictionary(), MassMail, Perpetuum.Services.Mail, ToSimpleDictionary()

### Community 1339 - "Entity (Community 1339)"
Cohesion: 0.60
Nodes (6): TrackedMail.cs, TrackedMail.cs, Perpetuum.Services.Mail, if(), TrackedMail, toDictionary()

### Community 1337 - "Entity (Community 1337)"
Cohesion: 0.33
Nodes (6): MarketAutoOrdersManager.cs, using(), RecalculatePricesAndRenewOrders(), Init(), catch(), if()

### Community 1295 - "Entity (Community 1295)"
Cohesion: 0.33
Nodes (6): Reprocessor.cs, CollectReprocessSession(), if(), RealMaxSlotsPerCharacter(), ReprocessQuery(), Reprocessor()

### Community 1294 - "Entity (Community 1294)"
Cohesion: 0.33
Nodes (6): ProductionFacilityEx.cs, OnPBSStopFacility(), OnPBSStartFacility(), catch(), Perpetuum.Services.ProductionEngine.Facilities, using()

### Community 1293 - "Entity (Community 1293)"
Cohesion: 0.33
Nodes (6): MissionSwitch.cs, switch(), if(), GenxyException(), CanUse(), PerpetuumException()

### Community 1204 - "Entity (Community 1204)"
Cohesion: 0.60
Nodes (6): ChangeModule.cs, ChangeModule.cs, ChangeModule(), using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1203 - "Entity (Community 1203)"
Cohesion: 0.33
Nodes (6): FieldEccmEffectGenerator.cs, GetTargetsByPosition(), if(), FieldEccmEffectGenerator(), AddProperty(), ApplyFieldEffect()

### Community 1202 - "Entity (Community 1202)"
Cohesion: 0.33
Nodes (6): Observer.cs, Subscribe(), Perpetuum.Reactive, Observer, Dispose(), OnError()

### Community 1320 - "Entity (Community 1320)"
Cohesion: 0.60
Nodes (6): ServerInfoService.cs, ServerInfoService.cs, if(), Update(), Perpetuum.Services.Relay, ServerInfoService()

### Community 1321 - "Entity (Community 1321)"
Cohesion: 0.33
Nodes (6): RandomCalibrationProgram.cs, if(), foreach(), CollectComponentsFromMission(), SetComponents(), RandomCalibrationProgram()

### Community 1319 - "Entity (Community 1319)"
Cohesion: 0.33
Nodes (6): PBSConnection.cs, WriteLog(), PBSConnection(), AddWeight(), GetHashCode(), if()

### Community 1428 - "Entity (Community 1428)"
Cohesion: 0.60
Nodes (6): WreckBeamBuilder.cs, WreckBeamBuilder.cs, GetWreckBeamType(), Build(), Perpetuum.Units, WreckBeamBuilder()

### Community 1429 - "Entity (Community 1429)"
Cohesion: 0.33
Nodes (6): ItemHelper.cs, if(), LoadItem(), LoadItemOrThrow(), PerpetuumException(), Perpetuum.Items.Helpers

### Community 1427 - "Entity (Community 1427)"
Cohesion: 0.60
Nodes (6): CharacterNickHistory.cs, CharacterNickHistory.cs, Perpetuum.RequestHandlers.Characters, foreach(), CharacterNickHistory, HandleRequest()

### Community 1229 - "Entity (Community 1229)"
Cohesion: 0.33
Nodes (6): TimedProcess.cs, Stop(), Perpetuum.Threading.Process, if(), Start(), catch()

### Community 1228 - "Entity (Community 1228)"
Cohesion: 0.60
Nodes (6): PresenceConfiguration.cs, PresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, ToString(), DirectPresenceConfiguration(), PresenceConfiguration()

### Community 1375 - "Entity (Community 1375)"
Cohesion: 0.33
Nodes (6): FlockConfigurationBuilder.cs, FlockConfigurationBuilder(), Build(), WithDefinition(), With(), SetID()

### Community 1373 - "Entity (Community 1373)"
Cohesion: 0.60
Nodes (6): EntityFactory.cs, EntityFactory.cs, Perpetuum.EntityFramework, if(), EntityFactory(), Create()

### Community 1374 - "Entity (Community 1374)"
Cohesion: 0.60
Nodes (6): RobotTemplateList.cs, RobotTemplateList.cs, RobotTemplateList(), SendRobotTemplateList(), HandleRequest(), Perpetuum.RequestHandlers.RobotTemplates

### Community 1508 - "Entity (Community 1508)"
Cohesion: 0.60
Nodes (6): MissionGetOptions.cs, MissionGetOptions.cs, MissionGetOptions(), Perpetuum.RequestHandlers.Missions, if(), HandleRequest()

### Community 1509 - "Entity (Community 1509)"
Cohesion: 0.60
Nodes (6): PBSSetReinforceOffset.cs, PBSSetReinforceOffset.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSSetReinforceOffset

### Community 1510 - "Entity (Community 1510)"
Cohesion: 0.60
Nodes (6): RedeemableItemActivate.cs, RedeemableItemActivate.cs, HandleRequest(), using(), RedeemableItemActivate(), Perpetuum.RequestHandlers

### Community 1498 - "Entity (Community 1498)"
Cohesion: 0.60
Nodes (6): GiftOpen.cs, GiftOpen.cs, HandleRequest(), GiftOpen(), Perpetuum.RequestHandlers, using()

### Community 1497 - "Entity (Community 1497)"
Cohesion: 0.33
Nodes (6): FieldReactorStabilizerEffectGenerator.cs, FieldReactorStabilizerEffectGenerator(), GetTargetsByPosition(), AddProperty(), if(), ApplyFieldEffect()

### Community 1496 - "Entity (Community 1496)"
Cohesion: 0.60
Nodes (6): IRoamingPathFinder.cs, IRoamingPathFinder.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, IRoamingPathFinder, FindSpawnPosition(), FindNextRoamingPosition()

### Community 1503 - "Entity (Community 1503)"
Cohesion: 0.33
Nodes (6): InterzonePresence.cs, InterzonePresence(), if(), OnPresenceExpired(), InterzoneRoamingPresence(), OnFlockRemoved()

### Community 1501 - "Entity (Community 1501)"
Cohesion: 0.60
Nodes (6): MailUsedFolders.cs, MailUsedFolders.cs, if(), Perpetuum.RequestHandlers.Mails, HandleRequest(), MailUsedFolders

### Community 1502 - "Entity (Community 1502)"
Cohesion: 0.60
Nodes (6): CorporationBulletinModerate.cs, CorporationBulletinModerate.cs, Perpetuum.RequestHandlers.Corporations, if(), CorporationBulletinModerate(), HandleRequest()

### Community 1142 - "Entity (Community 1142)"
Cohesion: 0.60
Nodes (6): ProductionRefine.cs, ProductionRefine.cs, ProductionRefine(), using(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1143 - "Entity (Community 1143)"
Cohesion: 0.60
Nodes (6): RequestInfiniteBox.cs, RequestInfiniteBox.cs, Perpetuum.RequestHandlers, HandleRequest(), RequestInfiniteBox, using()

### Community 1156 - "Entity (Community 1156)"
Cohesion: 0.60
Nodes (6): ProductionResearch.cs, ProductionResearch.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Production, ProductionResearch()

### Community 1155 - "Entity (Community 1155)"
Cohesion: 0.60
Nodes (6): ProductionUnrepairItem.cs, ProductionUnrepairItem.cs, using(), HandleRequest(), ProductionUnrepairItem, Perpetuum.RequestHandlers.Production

### Community 1154 - "Entity (Community 1154)"
Cohesion: 0.60
Nodes (6): CorporationCeoTakeOverStatus.cs, CorporationCeoTakeOverStatus.cs, if(), CorporationCeoTakeOverStatus(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1130 - "Entity (Community 1130)"
Cohesion: 0.60
Nodes (6): MassMailSend.cs, MassMailSend.cs, using(), MassMailSend, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1523 - "Entity (Community 1523)"
Cohesion: 0.60
Nodes (6): GetAggregateFields.cs, GetAggregateFields.cs, HandleRequest(), GetAggregateFields(), LoadAggregateInfos(), Perpetuum.RequestHandlers

### Community 1129 - "Entity (Community 1129)"
Cohesion: 0.60
Nodes (6): UndockSpawnPositionSelector.cs, UndockSpawnPositionSelector.cs, SelectSpawnPosition(), Visit(), UndockSpawnPositionSelector, Perpetuum.Units.DockingBases

### Community 1524 - "Entity (Community 1524)"
Cohesion: 0.60
Nodes (6): CorporationDeleteMyApplication.cs, CorporationDeleteMyApplication.cs, if(), CorporationDeleteMyApplication, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1522 - "Entity (Community 1522)"
Cohesion: 0.60
Nodes (6): TradeRetractOffer.cs, TradeRetractOffer.cs, Perpetuum.RequestHandlers.Trades, TradeRetractOffer(), lock(), HandleRequest()

### Community 1529 - "Entity (Community 1529)"
Cohesion: 0.60
Nodes (6): EquipAmmo.cs, EquipAmmo.cs, HandleRequest(), using(), EquipAmmo(), Perpetuum.RequestHandlers

### Community 1527 - "Entity (Community 1527)"
Cohesion: 0.60
Nodes (6): IntrusionEnabler.cs, IntrusionEnabler.cs, foreach(), IntrusionEnabler(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1528 - "Entity (Community 1528)"
Cohesion: 0.60
Nodes (6): PbsGetReimburseInfo.cs, PbsGetReimburseInfo.cs, PBSGetReimburseInfo, SendReimburseInfo(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1491 - "Entity (Community 1491)"
Cohesion: 0.60
Nodes (6): UpdateNews.cs, UpdateNews.cs, UpdateNews, Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1490 - "Entity (Community 1490)"
Cohesion: 0.60
Nodes (6): ProductionHistory.cs, ProductionHistory.cs, if(), ProductionHistory, Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1489 - "Entity (Community 1489)"
Cohesion: 0.60
Nodes (6): TransportAssignmentSubmit.cs, TransportAssignmentSubmit.cs, TransportAssignmentSubmit, using(), HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1413 - "Entity (Community 1413)"
Cohesion: 0.60
Nodes (6): TransportAssignmentRetrieve.cs, TransportAssignmentRetrieve.cs, HandleRequest(), TransportAssignmentRetrieve, using(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1414 - "Entity (Community 1414)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionDelete.cs, CorporationHangarFolderSectionDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionDelete(), using()

### Community 1412 - "Entity (Community 1412)"
Cohesion: 0.33
Nodes (6): ZoneFillGroundTypeRandom.cs, PickRandom(), ZoneFillGroundTypeRandom, HandleRequest(), Perpetuum.RequestHandlers.Zone, IsGroundTypeFilled()

### Community 1234 - "Entity (Community 1234)"
Cohesion: 0.60
Nodes (6): INpcReinforcementsRepository.cs, INpcReinforcementsRepository.cs, CreateNpcBossAddSpawn(), CreateOreNPCSpawn(), Perpetuum.Zones.NpcSystem.Reinforcements, INpcReinforcementsRepository

### Community 1235 - "Entity (Community 1235)"
Cohesion: 0.60
Nodes (6): ArtifactRefresher.cs, ArtifactRefresher.cs, ArtifactRefresher, Perpetuum.Services, DoRefresh(), Update()

### Community 1233 - "Entity (Community 1233)"
Cohesion: 0.60
Nodes (6): ITechTreeInfoService.cs, ITechTreeInfoService.cs, Perpetuum.Services.TechTree, GetGroupInfos(), ITechTreeInfoService, GetNodes()

### Community 1220 - "Entity (Community 1220)"
Cohesion: 0.60
Nodes (6): GateDeployer.cs, GateDeployer.cs, Deploy(), CheckBlockingAndThrow(), GateDeployer(), Perpetuum.Zones.Gates

### Community 1219 - "Entity (Community 1219)"
Cohesion: 0.60
Nodes (6): LayerExtensions.cs, LayerExtensions.cs, IsValidPosition(), if(), for(), Perpetuum.Zones.Terrains

### Community 1187 - "Entity (Community 1187)"
Cohesion: 0.60
Nodes (6): PollGet.cs, PollGet.cs, if(), HandleRequest(), PollGet, Perpetuum.RequestHandlers

### Community 1186 - "Entity (Community 1186)"
Cohesion: 0.60
Nodes (6): CorporationForceInfo.cs, CorporationForceInfo.cs, using(), CorporationForceInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1176 - "Entity (Community 1176)"
Cohesion: 0.60
Nodes (6): ExtensionTest.cs, ExtensionTest.cs, HandleRequest(), ExtensionTest(), Perpetuum.RequestHandlers.Extensions, using()

### Community 1175 - "Entity (Community 1175)"
Cohesion: 0.60
Nodes (6): JumpAnywhere.cs, JumpAnywhere.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), JumpAnywhere()

### Community 1486 - "Entity (Community 1486)"
Cohesion: 0.33
Nodes (6): SoapClient.cs, if(), InvokeAsync(), SoapClient(), GetWebResponse(), using()

### Community 1485 - "Entity (Community 1485)"
Cohesion: 0.60
Nodes (6): ConnectionSettings.cs, ConnectionSettings.cs, BuildConnectionString(), if(), Perpetuum.AdminTool.Settings, ConnectionSettings

### Community 1487 - "Entity (Community 1487)"
Cohesion: 0.60
Nodes (6): GetRifts.cs, GetRifts.cs, if(), Perpetuum.RequestHandlers.Zone, GetRifts, HandleRequest()

### Community 1182 - "Entity (Community 1182)"
Cohesion: 0.60
Nodes (6): GangCreate.cs, GangCreate.cs, Perpetuum.RequestHandlers.Gangs, GangCreate(), using(), HandleRequest()

### Community 1180 - "Entity (Community 1180)"
Cohesion: 0.60
Nodes (6): RemoteControlledUnit.cs, RemoteControlledUnit.cs, Initialize(), Perpetuum.Zones.RemoteControl, RemoteControlledUnit, AddProperty()

### Community 1181 - "Entity (Community 1181)"
Cohesion: 0.60
Nodes (6): CorporationVoteDelete.cs, CorporationVoteDelete.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteDelete

### Community 1167 - "Entity (Community 1167)"
Cohesion: 0.60
Nodes (6): MineralScanResultUploadFromItem.cs, MineralScanResultUploadFromItem.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, MineralScanResultUploadFromItem

### Community 1166 - "Entity (Community 1166)"
Cohesion: 0.60
Nodes (6): EnableSelfTeleport.cs, EnableSelfTeleport.cs, if(), Perpetuum.RequestHandlers, EnableSelfTeleport(), HandleRequest()

### Community 1165 - "Entity (Community 1165)"
Cohesion: 0.33
Nodes (6): ZoneManager.cs, ZoneManager, TryGetPlayer(), GetPlayer(), IZoneManager, Perpetuum.Zones

### Community 1471 - "Entity (Community 1471)"
Cohesion: 0.33
Nodes (6): PBSFacilityUpgradeNode.cs, PBSFacilityUpgradeNode(), ActiveEnergyState(), WarmUpenergyState(), EnergyStateFactory(), if()

### Community 1472 - "Entity (Community 1472)"
Cohesion: 0.60
Nodes (6): TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp.cs, TransportAssignmentGiveUp, using(), Perpetuum.RequestHandlers.TransportAssignments, HandleRequest()

### Community 1473 - "Entity (Community 1473)"
Cohesion: 0.60
Nodes (6): InverseBoolConverter.cs, InverseBoolConverter.cs, InverseBoolConverter, Perpetuum.AdminTool.Common, ConvertBack(), Convert()

### Community 1466 - "Entity (Community 1466)"
Cohesion: 0.60
Nodes (6): CorporationHangarListAll.cs, CorporationHangarListAll.cs, CorporationHangarListAll(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1464 - "Entity (Community 1464)"
Cohesion: 0.60
Nodes (6): PBSFeedItemsHander.cs, PBSFeedItemsHander.cs, using(), PBSFeedItemsHander, HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS

### Community 1465 - "Entity (Community 1465)"
Cohesion: 0.60
Nodes (6): ProductionLineDelete.cs, ProductionLineDelete.cs, using(), ProductionLineDelete(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1200 - "Entity (Community 1200)"
Cohesion: 0.60
Nodes (6): WeatherObservers.cs, WeatherObservers.cs, _onNext(), WeatherMonitor(), Perpetuum.Services.Weather, WeatherEventListener()

### Community 1199 - "Entity (Community 1199)"
Cohesion: 0.33
Nodes (6): FittingPresetRepositoryBase.cs, if(), Delete(), Insert(), Perpetuum.Robots.Fitting, Update()

### Community 1198 - "Entity (Community 1198)"
Cohesion: 0.60
Nodes (6): MailOpen.cs, MailOpen.cs, using(), HandleRequest(), MailOpen, Perpetuum.RequestHandlers.Mails

### Community 1246 - "Entity (Community 1246)"
Cohesion: 0.33
Nodes (6): AutoMarketOrdersViewModel.cs, CanRefresh(), OnOrderTypeFilterChanged(), if(), foreach(), ApplyFilter()

### Community 1247 - "Entity (Community 1247)"
Cohesion: 0.60
Nodes (6): VolunteerCEO.cs, VolunteerCEO.cs, Perpetuum.Groups.Corporations, ToString(), ToDictionary(), VolunteerCEO

### Community 1452 - "Entity (Community 1452)"
Cohesion: 0.60
Nodes (6): CharacterSettingsGet.cs, CharacterSettingsGet.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSettingsGet

### Community 1450 - "Entity (Community 1450)"
Cohesion: 0.60
Nodes (6): CorporationSetColor.cs, CorporationSetColor.cs, using(), CorporationSetColor, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1451 - "Entity (Community 1451)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactReader.cs, TrainingZoneArtifactReader.cs, Perpetuum.Zones.Artifacts.Repositories, TrainingZoneArtifactReader, Artifact(), GetArtifacts()

### Community 1526 - "Entity (Community 1526)"
Cohesion: 0.60
Nodes (6): MissionAbort.cs, MissionAbort.cs, Perpetuum.RequestHandlers.Missions, MissionAbort(), HandleRequest(), using()

### Community 1525 - "Entity (Community 1525)"
Cohesion: 0.33
Nodes (6): Guard.cs, ArgumentNullException(), IsNotNull(), Open.Nat.Utils, IsInRange(), IsTrue()

### Community 1243 - "Entity (Community 1243)"
Cohesion: 0.60
Nodes (6): Scanner.Tile.cs, Scanner.Tile.cs, OnMineralScanned(), if(), Visit(), Perpetuum.Zones.Scanning.Scanners

### Community 1242 - "Entity (Community 1242)"
Cohesion: 0.33
Nodes (6): SlopeLayer.cs, UpdateSlope(), UpdateSlopeByArea(), CheckSlope(), for(), SlopeLayer()

### Community 1241 - "Entity (Community 1241)"
Cohesion: 0.60
Nodes (6): TrainingKillSwitch.cs, TrainingKillSwitch.cs, UseItem(), Perpetuum.Zones.Training, if(), TrainingKillSwitch

### Community 1281 - "Entity (Community 1281)"
Cohesion: 0.60
Nodes (6): StabilityBonusThreshold.cs, StabilityBonusThreshold.cs, StabilityBonusThreshold(), Perpetuum.Zones.Intrusion, ToString(), ToDictionary()

### Community 1280 - "Entity (Community 1280)"
Cohesion: 0.60
Nodes (6): CharacterTransactionLogger.cs, CharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, BuildCommand(), CharacterTransactionLogger, if()

### Community 1279 - "Entity (Community 1279)"
Cohesion: 0.60
Nodes (6): MaterialInfo.cs, MaterialInfo.cs, ToItem(), MaterialInfo, ItemInfo(), Perpetuum.Zones.Terrains.Materials

### Community 1173 - "Entity (Community 1173)"
Cohesion: 0.60
Nodes (6): MissionSpotUpdate.cs, MissionSpotUpdate.cs, HandleRequest(), using(), MissionSpotUpdate, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1171 - "Entity (Community 1171)"
Cohesion: 0.60
Nodes (6): EpForActivityDailyLog.cs, EpForActivityDailyLog.cs, Perpetuum.RequestHandlers, foreach(), HandleRequest(), EpForActivityDailyLog

### Community 1172 - "Entity (Community 1172)"
Cohesion: 0.60
Nodes (6): ZoneDisplayMissionRandomPoints.cs, ZoneDisplayMissionRandomPoints.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, foreach(), HandleRequest(), ZoneDisplayMissionRandomPoints()

### Community 1213 - "Entity (Community 1213)"
Cohesion: 0.33
Nodes (6): IndustrialTurret.cs, if(), EjectCargo(), Kill(), IsHostile(), IndustrialTurret()

### Community 1212 - "Entity (Community 1212)"
Cohesion: 0.60
Nodes (6): DelegateConverter.cs, DelegateConverter.cs, Convert(), Perpetuum.Converters, DelegateConverter(), _converter()

### Community 1211 - "Entity (Community 1211)"
Cohesion: 0.33
Nodes (6): ItemScannerModule.cs, Perpetuum.Zones.Scanning.Modules, ScanItems(), ItemScannerModule(), BuildScanResultPacket(), HandleOffensivePVPCheck()

### Community 1273 - "Entity (Community 1273)"
Cohesion: 0.60
Nodes (6): NpcEventMessage.cs, NpcEventMessage.cs, GetPlayerKiller(), GetMessage(), NpcMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 1272 - "Entity (Community 1272)"
Cohesion: 0.60
Nodes (6): UnlockedSpark.cs, UnlockedSpark.cs, Perpetuum.Services.Sparks, ToDictionary(), if(), UnlockedSpark()

### Community 1271 - "Entity (Community 1271)"
Cohesion: 0.60
Nodes (6): LimitedBoxContainer.cs, LimitedBoxContainer.cs, Perpetuum.Containers, LimitedBoxContainer, AcceptVisitor(), if()

### Community 1237 - "Entity (Community 1237)"
Cohesion: 0.33
Nodes (6): PlayerMoveChecker.cs, if(), catch(), Dispose(), PlayerMoveCheckQueue(), PlayerMoveChecker()

### Community 1236 - "Entity (Community 1236)"
Cohesion: 0.33
Nodes (6): LayerHelper.cs, if(), UpdateControlInfoWithinRange(), for(), ProcessCircleHardEdge(), using()

### Community 1426 - "Entity (Community 1426)"
Cohesion: 0.60
Nodes (6): UseItemVisitor.cs, UseItemVisitor.cs, Perpetuum.RequestHandlers.Zone, UseItemVisitor(), Visit(), if()

### Community 1425 - "Entity (Community 1425)"
Cohesion: 0.60
Nodes (6): CorporationDeleteApplication.cs, CorporationDeleteApplication.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationDeleteApplication

### Community 1264 - "Entity (Community 1264)"
Cohesion: 0.33
Nodes (6): RandomWalkableAroundPositionFinder.cs, Find(), FindClosestWalkable(), Perpetuum.Zones.Finders.PositionFinders, GetRandomPos(), CheckResult()

### Community 1265 - "Entity (Community 1265)"
Cohesion: 0.33
Nodes (6): EffectModule.cs, CanApplyEffect(), AcceptVisitor(), OnAction(), OnStateChanged(), Perpetuum.Modules.EffectModules

### Community 1263 - "Entity (Community 1263)"
Cohesion: 0.60
Nodes (6): ZoneEffectReader.cs, ZoneEffectReader.cs, Perpetuum.Zones.Effects.ZoneEffects, CreateZoneEffectFromRecord(), catch(), GetStaticZoneEffects()

### Community 1149 - "Entity (Community 1149)"
Cohesion: 0.60
Nodes (6): CharacterList.cs, CharacterList.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterList(), foreach()

### Community 1147 - "Entity (Community 1147)"
Cohesion: 0.60
Nodes (6): CharacterTransferCredit.cs, CharacterTransferCredit.cs, Perpetuum.RequestHandlers.Characters, if(), CharacterTransferCredit, HandleRequest()

### Community 1148 - "Entity (Community 1148)"
Cohesion: 0.33
Nodes (6): ProximityProbe.cs, CreateInfoDictionaryForProximityProbe(), GetVisibleUnits(), if(), GetThis(), UpdateVisibility()

### Community 1253 - "Entity (Community 1253)"
Cohesion: 0.33
Nodes (6): HunterRetreatAI.cs, ToHunterPatrolAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.HunterDrones, Update(), ToHunterRetreatAI()

### Community 1252 - "Entity (Community 1252)"
Cohesion: 0.60
Nodes (6): Node.cs, Node.cs, Perpetuum.Zones.NpcSystem.AI, CompareTo(), GetHashCode(), Node()

### Community 1251 - "Entity (Community 1251)"
Cohesion: 0.33
Nodes (6): NewRobotDialogViewModel.cs, TryAdd(), foreach(), catch(), if(), OnPropertyChanged()

### Community 1444 - "Entity (Community 1444)"
Cohesion: 0.60
Nodes (6): ZoneRemoveByDefinition.cs, ZoneRemoveByDefinition.cs, Perpetuum.RequestHandlers.Zone, ZoneRemoveByDefinition, HandleRequest(), foreach()

### Community 1445 - "Entity (Community 1445)"
Cohesion: 0.60
Nodes (6): CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete.cs, CorporationBulletinEntryDelete(), HandleRequest(), if(), Perpetuum.RequestHandlers.Corporations

### Community 1443 - "Entity (Community 1443)"
Cohesion: 0.60
Nodes (6): ZoneSampleEnvironment.cs, ZoneSampleEnvironment.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using(), ZoneSampleEnvironment

### Community 1210 - "Entity (Community 1210)"
Cohesion: 0.60
Nodes (6): CorporationFittingPresetRepository.cs, CorporationFittingPresetRepository.cs, GetAll(), CorporationFittingPresetRepository(), Perpetuum.Robots.Fitting, Get()

### Community 1297 - "Entity (Community 1297)"
Cohesion: 0.60
Nodes (6): GangModule.cs, GangModule.cs, GangModule(), AddProperty(), SetupEffect(), Perpetuum.Modules

### Community 1296 - "Entity (Community 1296)"
Cohesion: 0.33
Nodes (6): RiftManager.cs, RiftManager(), FindSpawnPosition(), SpawnRift(), PveRiftSpawnPositionFinder(), PvpRiftSpawnPositionFinder()

### Community 1196 - "Entity (Community 1196)"
Cohesion: 0.60
Nodes (6): MissionResolveTest.cs, MissionResolveTest.cs, MissionResolveTest(), if(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1195 - "Entity (Community 1195)"
Cohesion: 0.60
Nodes (6): CorporationPayOut.cs, CorporationPayOut.cs, using(), CorporationPayOut, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1371 - "Entity (Community 1371)"
Cohesion: 0.60
Nodes (6): RequestStarterRobot.cs, RequestStarterRobot.cs, using(), HandleRequest(), Perpetuum.RequestHandlers, RequestStarterRobot

### Community 1372 - "Entity (Community 1372)"
Cohesion: 0.60
Nodes (6): NpcEgg.cs, NpcEgg.cs, Initialize(), NpcEgg, OnSummonSuccess(), Perpetuum.Zones.NpcSystem

### Community 1475 - "Entity (Community 1475)"
Cohesion: 0.60
Nodes (6): CorporationTransfer.cs, CorporationTransfer.cs, Perpetuum.RequestHandlers.Corporations, CorporationTransfer, HandleRequest(), using()

### Community 1474 - "Entity (Community 1474)"
Cohesion: 0.60
Nodes (6): ProductionInProgressHandler.cs, ProductionInProgressHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, if(), ProductionInProgressHandler()

### Community 1185 - "Entity (Community 1185)"
Cohesion: 0.60
Nodes (6): CorporationDocumentUpdateBody.cs, CorporationDocumentUpdateBody.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationDocumentUpdateBody

### Community 1184 - "Entity (Community 1184)"
Cohesion: 0.33
Nodes (6): StandingExtensions.cs, GetStandingForDefaultCorporations(), GetStandingForDefaultAlliances(), SendStandingToDefaultAlliances(), Perpetuum.Services.Standing, GetStanding()

### Community 1407 - "Entity (Community 1407)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogClear.cs, CorporationHangarLogClear.cs, CorporationHangarLogClear, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest()

### Community 1406 - "Entity (Community 1406)"
Cohesion: 0.60
Nodes (6): TransportAssignmentDeliver.cs, TransportAssignmentDeliver.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentDeliver, using(), HandleRequest()

### Community 1399 - "Entity (Community 1399)"
Cohesion: 0.60
Nodes (6): CorporationMyStandings.cs, CorporationMyStandings.cs, CorporationMyStandings(), if(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1397 - "Entity (Community 1397)"
Cohesion: 0.60
Nodes (6): CharacterIsOnline.cs, CharacterIsOnline.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterIsOnline()

### Community 1398 - "Entity (Community 1398)"
Cohesion: 0.60
Nodes (6): ZoneSOS.cs, ZoneSOS.cs, if(), ZoneSOS(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1393 - "Entity (Community 1393)"
Cohesion: 0.60
Nodes (6): TransactionLogEvent.cs, TransactionLogEvent.cs, TransactionLogEvent, Perpetuum.Common.Loggers.Transaction, TransactionLogEventBuilder(), Builder()

### Community 1394 - "Entity (Community 1394)"
Cohesion: 0.60
Nodes (6): CachedRobotTemplateReader.cs, CachedRobotTemplateReader.cs, Perpetuum.Items.Templates, CachedRobotTemplateReader(), GetAll(), Init()

### Community 1217 - "Entity (Community 1217)"
Cohesion: 0.60
Nodes (6): Movement.cs, Movement.cs, Update(), NullMovement, Perpetuum.Zones.Movements, Start()

### Community 1218 - "Entity (Community 1218)"
Cohesion: 0.60
Nodes (6): InactiveAI.cs, InactiveAI.cs, Perpetuum.Zones.NpcSystem.AI, InactiveAI(), Enter(), ToInactiveAI()

### Community 1388 - "Entity (Community 1388)"
Cohesion: 0.60
Nodes (6): MarketInsertStats.cs, MarketInsertStats.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using(), MarketInsertStats

### Community 1386 - "Entity (Community 1386)"
Cohesion: 0.60
Nodes (6): ForceStanding.cs, ForceStanding.cs, using(), Perpetuum.RequestHandlers.Standings, HandleRequest(), ForceStanding()

### Community 1387 - "Entity (Community 1387)"
Cohesion: 0.60
Nodes (6): BeamHelper.cs, BeamHelper.cs, GetBeamDelay(), GetBeamByDefinition(), Perpetuum.Zones.Beams, if()

### Community 1384 - "Entity (Community 1384)"
Cohesion: 0.33
Nodes (6): Container.Helpers.cs, GetOrThrow(), Perpetuum.Containers, return(), GetContainersWithItems(), Container

### Community 1385 - "Entity (Community 1385)"
Cohesion: 0.60
Nodes (6): CalibrationProgramCapsule.cs, CalibrationProgramCapsule.cs, CalibrationCapsuleRecord(), CalibrationProgramCapsule(), Activate(), Perpetuum.Items

### Community 1139 - "Entity (Community 1139)"
Cohesion: 0.60
Nodes (6): RelicsModule.cs, RelicsModule.cs, RelicsModule, if(), Load(), Perpetuum.Bootstrapper.Modules

### Community 1138 - "Entity (Community 1138)"
Cohesion: 0.60
Nodes (6): ItemCountOnZone.cs, ItemCountOnZone.cs, HandleRequest(), if(), ItemCountOnZone(), Perpetuum.RequestHandlers

### Community 1351 - "Entity (Community 1351)"
Cohesion: 0.60
Nodes (6): BaseGetInfo.cs, BaseGetInfo.cs, if(), HandleRequest(), BaseGetInfo(), Perpetuum.RequestHandlers

### Community 1350 - "Entity (Community 1350)"
Cohesion: 0.33
Nodes (6): DrillerModule.cs, if(), CheckEnablerEffect(), foreach(), DoExtractMinerals(), DrillerModule()

### Community 1349 - "Entity (Community 1349)"
Cohesion: 0.60
Nodes (6): Dock.cs, Dock.cs, Perpetuum.RequestHandlers.Zone, Dock, HandleRequest(), using()

### Community 1335 - "Entity (Community 1335)"
Cohesion: 0.33
Nodes (6): AltitudeLayer.cs, GetValue(), IAltitudeLayer, GetAltitude(), Perpetuum.Zones.Terrains, return()

### Community 1334 - "Entity (Community 1334)"
Cohesion: 0.60
Nodes (6): NullLootGenerator.cs, NullLootGenerator.cs, Perpetuum.Services.Looting, NullLootGenerator, Generate(), GetInfos()

### Community 1333 - "Entity (Community 1333)"
Cohesion: 0.33
Nodes (6): ItemShopEntry.cs, Perpetuum.Services.ItemShop, CheckGlobalLimit(), CreateTargetItem(), ToDictionary(), RemoveFromContainer()

### Community 1332 - "Entity (Community 1332)"
Cohesion: 0.60
Nodes (6): ErrorPacketBuilder.cs, ErrorPacketBuilder.cs, Perpetuum.Players, Packet(), ErrorPacketBuilder(), Build()

### Community 1331 - "Entity (Community 1331)"
Cohesion: 0.33
Nodes (6): GiveExtensionPointsService.cs, WasExtensionPointsCheckToday(), Perpetuum.Services.ExtensionService, DoGiveExtensionPointsToAccounts(), GiveExtensionPointsService, Update()

### Community 1506 - "Entity (Community 1506)"
Cohesion: 0.60
Nodes (6): GrowingNPCBasePresence.cs, GrowingNPCBasePresence.cs, InitStateMachine(), WithinRangeOfNPCBase(), Perpetuum.Zones.NpcSystem.Presences.GrowingPresences, GrowingNPCBasePresence()

### Community 1507 - "Entity (Community 1507)"
Cohesion: 0.60
Nodes (6): EffectPacketBuilder.cs, EffectPacketBuilder.cs, if(), Perpetuum.Zones.Effects, EffectPacketBuilder(), Build()

### Community 1336 - "Entity (Community 1336)"
Cohesion: 0.60
Nodes (6): Grid.NonGeneric.cs, Grid.NonGeneric.cs, Perpetuum.Collections.Spatial, Size(), Grid, CalculateGridSize()

### Community 1348 - "Entity (Community 1348)"
Cohesion: 0.60
Nodes (6): TrashItems.cs, TrashItems.cs, HandleRequest(), TrashItems, using(), Perpetuum.RequestHandlers

### Community 1347 - "Entity (Community 1347)"
Cohesion: 0.60
Nodes (6): MissionAdminTake.cs, MissionAdminTake.cs, using(), MissionAdminTake(), HandleRequest(), Perpetuum.RequestHandlers.Missions

### Community 1512 - "Entity (Community 1512)"
Cohesion: 0.60
Nodes (6): ZoneKillNPlants.cs, ZoneKillNPlants.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneKillNPlants

### Community 1511 - "Entity (Community 1511)"
Cohesion: 0.60
Nodes (6): ExtensionReset.cs, ExtensionReset.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionReset

### Community 1418 - "Entity (Community 1418)"
Cohesion: 0.60
Nodes (6): ZoneDrawBeam.cs, ZoneDrawBeam.cs, ZoneDrawBeam, Perpetuum.RequestHandlers.Zone, HandleRequest(), if()

### Community 1417 - "Entity (Community 1417)"
Cohesion: 0.60
Nodes (6): PBSNodeInfo.cs, PBSNodeInfo.cs, if(), HandleRequest(), Perpetuum.RequestHandlers.Zone.PBS, PBSNodeInfo

### Community 1346 - "Entity (Community 1346)"
Cohesion: 0.33
Nodes (6): TrashItems.cs, CheckContainerType(), Perpetuum.RequestHandlers.Zone.Containers, CheckCombatState(), CheckFieldTerminalRange(), CheckPvpState()

### Community 1345 - "Entity (Community 1345)"
Cohesion: 0.33
Nodes (6): ModuleTemplate.cs, ToDictionary(), OnValidate(), OnBuild(), CreateFromDictionary(), Perpetuum.Items.Templates

### Community 1137 - "Entity (Community 1137)"
Cohesion: 0.60
Nodes (6): PBSObjectSaver.cs, PBSObjectSaver.cs, if(), Perpetuum.Zones.PBS, PBSObjectSaver(), Update()

### Community 1136 - "Entity (Community 1136)"
Cohesion: 0.33
Nodes (6): AggressorAI.cs, Update(), ToAggressorAI(), Perpetuum.Zones.NpcSystem.AI, Exit(), ReturnToHomePosition()

### Community 1330 - "Entity (Community 1330)"
Cohesion: 0.33
Nodes (6): ExtensionReader.cs, ExtensionReader(), GetAllRaceExtensions(), GetCharacterDefaultExtensions(), if(), GetEnablerExtensions()

### Community 1329 - "Entity (Community 1329)"
Cohesion: 0.60
Nodes (6): ExtensionInfo.cs, ExtensionInfo.cs, ToDictionary(), ExtensionInfo(), Perpetuum.Services.ExtensionService, ToString()

### Community 1519 - "Entity (Community 1519)"
Cohesion: 0.60
Nodes (6): MissionAdminListAll.cs, MissionAdminListAll.cs, Perpetuum.RequestHandlers.Missions, MissionAdminListAll(), foreach(), HandleRequest()

### Community 1517 - "Entity (Community 1517)"
Cohesion: 0.60
Nodes (6): NpcLootRepository.cs, NpcLootRepository.cs, Perpetuum.AdminTool.Loot, while(), NpcLootRepository(), LoadAllAsync()

### Community 1518 - "Entity (Community 1518)"
Cohesion: 0.60
Nodes (6): TransferData.cs, TransferData.cs, TransferData(), HandleRequest(), if(), Perpetuum.RequestHandlers

### Community 1307 - "Entity (Community 1307)"
Cohesion: 0.33
Nodes (6): ModuleProperty.cs, foreach(), CalculateValue(), AddEffectModifier(), Perpetuum.Modules.ModuleProperties, IsRelated()

### Community 1306 - "Entity (Community 1306)"
Cohesion: 0.60
Nodes (6): ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment.cs, ZoneDrawDecorEnvironment, using(), HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1305 - "Entity (Community 1305)"
Cohesion: 0.33
Nodes (6): ProductionDataAccess.cs, ProductionDecalibration(), ProductionComponent(), Perpetuum.Services.ProductionEngine, Init(), ItemResearchLevelFilter()

### Community 1174 - "Entity (Community 1174)"
Cohesion: 0.60
Nodes (6): MarketStateRequestHandler.cs, MarketStateRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketStateRequestHandler(), GetMarketState()

### Community 1208 - "Entity (Community 1208)"
Cohesion: 0.33
Nodes (6): MobileStrongholdTeleport.cs, Perpetuum.Zones.Teleporting, Activate(), AcceptVisitor(), ToDictionary(), GetTeleportDescriptions()

### Community 1209 - "Entity (Community 1209)"
Cohesion: 0.60
Nodes (6): DataReaderExtensions.cs, DataReaderExtensions.cs, Perpetuum.Data, return(), ToEnumerable(), while()

### Community 1326 - "Entity (Community 1326)"
Cohesion: 0.33
Nodes (6): EconomyRepository.cs, var(), LoadCategoryRowsAsync(), Perpetuum.AdminTool.Economy, while(), LoadAutoMarketRowsAsync()

### Community 1327 - "Entity (Community 1327)"
Cohesion: 0.60
Nodes (6): AnonymousBuilder.cs, AnonymousBuilder.cs, Build(), builder(), AnonymousBuilder(), Perpetuum.Builders

### Community 1325 - "Entity (Community 1325)"
Cohesion: 0.33
Nodes (6): QuadTree.cs, while(), Query(), Perpetuum.Collections.Spatial, for(), foreach()

### Community 1468 - "Entity (Community 1468)"
Cohesion: 0.60
Nodes (6): CorporationGetDelegates.cs, CorporationGetDelegates.cs, HandleRequest(), CorporationGetDelegates, Perpetuum.RequestHandlers.Corporations, if()

### Community 1467 - "Entity (Community 1467)"
Cohesion: 0.60
Nodes (6): ProductionMergeResearchKitsMulti.cs, ProductionMergeResearchKitsMulti.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionMergeResearchKitsMulti()

### Community 1477 - "Entity (Community 1477)"
Cohesion: 0.60
Nodes (6): ZoneCopyGroundType.cs, ZoneCopyGroundType.cs, Perpetuum.RequestHandlers, for(), HandleRequest(), ZoneCopyGroundType()

### Community 1476 - "Entity (Community 1476)"
Cohesion: 0.60
Nodes (6): MailDeleteFolder.cs, MailDeleteFolder.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailDeleteFolder, using()

### Community 1480 - "Entity (Community 1480)"
Cohesion: 0.60
Nodes (6): ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment.cs, ZoneSampleDecorEnvironment, HandleRequest(), using(), Perpetuum.RequestHandlers.Zone

### Community 1478 - "Entity (Community 1478)"
Cohesion: 0.60
Nodes (6): MaterialHelper.cs, MaterialHelper.cs, GetMaterialInfo(), MaterialHelper(), Perpetuum.Zones.Terrains.Materials, LoadMaterials()

### Community 1479 - "Entity (Community 1479)"
Cohesion: 0.60
Nodes (6): ProductionCancel.cs, ProductionCancel.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionCancel()

### Community 1309 - "Entity (Community 1309)"
Cohesion: 0.33
Nodes (6): ContainerLogger.cs, foreach(), ContainerLogger(), AddLogEntry(), if(), WriteLog()

### Community 1308 - "Entity (Community 1308)"
Cohesion: 0.33
Nodes (6): PortalSpawner.cs, HandleMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetValidPosition(), return(), ValidateMessage()

### Community 1227 - "Entity (Community 1227)"
Cohesion: 0.33
Nodes (6): TimeRange.cs, ToString(), return(), FromLength(), GetHashCode(), Perpetuum

### Community 1226 - "Entity (Community 1226)"
Cohesion: 0.33
Nodes (6): GameAdminCommands.cs, ParseAdminCommand(), TryInvokeCommand(), if(), WriteLogToDb(), AdminCommandRouter()

### Community 1141 - "Entity (Community 1141)"
Cohesion: 0.60
Nodes (6): GetIntrusionSiteInfo.cs, GetIntrusionSiteInfo.cs, Perpetuum.RequestHandlers.Intrusion, if(), HandleRequest(), GetIntrusionSiteInfo

### Community 1140 - "Entity (Community 1140)"
Cohesion: 0.60
Nodes (6): ZoneDecorLock.cs, ZoneDecorLock.cs, ZoneDecorLock, using(), Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1126 - "Entity (Community 1126)"
Cohesion: 0.60
Nodes (6): CorporationCreate.cs, CorporationCreate.cs, CorporationCreate(), Perpetuum.RequestHandlers.Corporations, foreach(), HandleRequest()

### Community 1127 - "Entity (Community 1127)"
Cohesion: 0.33
Nodes (6): RetreatIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones

### Community 1239 - "Entity (Community 1239)"
Cohesion: 0.60
Nodes (6): IRequestHandler.cs, IRequestHandler.cs, IRequestHandler, HandleRequest(), Perpetuum.Host.Requests, RequestHandlerProfiler()

### Community 1238 - "Entity (Community 1238)"
Cohesion: 0.33
Nodes (6): MiningAmmo.cs, CalculateValue(), TryGetMiningAmmoModifier(), Perpetuum.Modules, ApplyMiningAmountModifier(), AddProperty()

### Community 1197 - "Entity (Community 1197)"
Cohesion: 0.60
Nodes (6): CorporationRename.cs, CorporationRename.cs, Perpetuum.RequestHandlers.Corporations, using(), CorporationRename(), HandleRequest()

### Community 1223 - "Entity (Community 1223)"
Cohesion: 0.60
Nodes (6): IBlobHandler.cs, IBlobHandler.cs, ApplyBlobPenalty(), IBlobHandler, Perpetuum.Zones.Blobs, UpdateBlob()

### Community 1224 - "Entity (Community 1224)"
Cohesion: 0.60
Nodes (6): IBeamService.cs, IBeamService.cs, Add(), Perpetuum.Zones.Beams, Clear(), IBeamService

### Community 1222 - "Entity (Community 1222)"
Cohesion: 0.33
Nodes (6): Channel.cs, SendToOne(), if(), Channel(), GetMember(), SendToAll()

### Community 1285 - "Entity (Community 1285)"
Cohesion: 0.33
Nodes (6): AddSetMemberViewModel.cs, Perpetuum.AdminTool.ViewModels, OnFilterTextChanged(), AddSetMemberViewModel(), foreach(), MatchesFilter()

### Community 1284 - "Entity (Community 1284)"
Cohesion: 0.60
Nodes (6): CharacterCreditService.cs, CharacterCreditService.cs, Perpetuum.Accounting.Characters, CharacterCreditService, SetCredit(), GetCredit()

### Community 1454 - "Entity (Community 1454)"
Cohesion: 0.60
Nodes (6): ExtensionHistory.cs, ExtensionHistory.cs, ExtensionHistory(), GetExtensionHistory(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1453 - "Entity (Community 1453)"
Cohesion: 0.60
Nodes (6): PBSSetBaseDeconstruct.cs, PBSSetBaseDeconstruct.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSSetBaseDeconstruct, HandleRequest(), using()

### Community 1276 - "Entity (Community 1276)"
Cohesion: 0.60
Nodes (6): ICharacterCreditService.cs, ICharacterCreditService.cs, Perpetuum.Accounting.Characters, ICharacterCreditService, GetCredit(), SetCredit()

### Community 1277 - "Entity (Community 1277)"
Cohesion: 0.33
Nodes (6): FlockRepository.cs, FlockSummary, FlockLoad, LoadAllAsync(), Perpetuum.AdminTool.Npc, LoadByPresenceAsync()

### Community 1275 - "Entity (Community 1275)"
Cohesion: 0.33
Nodes (6): PlantRule.cs, ToString(), return(), GetBlockingHeight(), CheckConsistency(), PlantRule()

### Community 1390 - "Entity (Community 1390)"
Cohesion: 0.60
Nodes (6): ItemUnpacker.cs, ItemUnpacker.cs, Perpetuum.Items, ItemUnpacker, Visit(), Unpack()

### Community 1389 - "Entity (Community 1389)"
Cohesion: 0.60
Nodes (6): AddNews.cs, AddNews.cs, HandleRequest(), AddNews, Perpetuum.RequestHandlers, using()

### Community 1401 - "Entity (Community 1401)"
Cohesion: 0.60
Nodes (6): ZoneHealAllWalls.cs, ZoneHealAllWalls.cs, HandleRequest(), ZoneHealAllWalls, Perpetuum.RequestHandlers.Zone, if()

### Community 1400 - "Entity (Community 1400)"
Cohesion: 0.60
Nodes (6): CorporationDocumentCreate.cs, CorporationDocumentCreate.cs, Perpetuum.RequestHandlers.Corporations, if(), HandleRequest(), CorporationDocumentCreate

### Community 1410 - "Entity (Community 1410)"
Cohesion: 0.33
Nodes (6): CorporateHangar.cs, if(), foreach(), HasAccess(), return(), CheckAllowedTypesForAddAndThrowIfFailed()

### Community 1411 - "Entity (Community 1411)"
Cohesion: 0.60
Nodes (6): Account.cs, Account.cs, ForceConfirmEmail(), ToDictionary(), Account, Perpetuum.Accounting

### Community 1268 - "Entity (Community 1268)"
Cohesion: 0.60
Nodes (6): ColoredConsoleLogger.cs, ColoredConsoleLogger.cs, Log(), Perpetuum.Log.Loggers, switch(), ColoredConsoleLogger()

### Community 1269 - "Entity (Community 1269)"
Cohesion: 0.60
Nodes (6): CompositeLogger.cs, CompositeLogger.cs, Perpetuum.Log.Loggers, Log(), CompositeLogger(), foreach()

### Community 1261 - "Entity (Community 1261)"
Cohesion: 0.60
Nodes (6): IArtifactRepository.cs, IArtifactRepository.cs, InsertArtifact(), IArtifactRepository, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories

### Community 1260 - "Entity (Community 1260)"
Cohesion: 0.33
Nodes (6): ItemDeployer.cs, CreateDeployableItem(), if(), Perpetuum.Deployers, CanDeploy(), PerpetuumException()

### Community 1259 - "Entity (Community 1259)"
Cohesion: 0.60
Nodes (6): UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder.cs, UnitPropertiesUpdatePacketBuilder(), Perpetuum.Units, foreach(), Build()

### Community 1161 - "Entity (Community 1161)"
Cohesion: 0.60
Nodes (6): PBSSetConnectionWeight.cs, PBSSetConnectionWeight.cs, PBSSetConnectionWeight, Perpetuum.RequestHandlers.Zone.PBS, using(), HandleRequest()

### Community 1160 - "Entity (Community 1160)"
Cohesion: 0.60
Nodes (6): MailDelete.cs, MailDelete.cs, Perpetuum.RequestHandlers.Mails, MailDelete, HandleRequest(), using()

### Community 1449 - "Entity (Community 1449)"
Cohesion: 0.60
Nodes (6): ZoneMakeGotoXY.cs, ZoneMakeGotoXY.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), foreach(), ZoneMakeGotoXY()

### Community 1448 - "Entity (Community 1448)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockDelete.cs, ZoneNpcFlockDelete.cs, Perpetuum.RequestHandlers.Zone, using(), HandleRequest(), ZoneNpcFlockDelete()

### Community 1447 - "Entity (Community 1447)"
Cohesion: 0.33
Nodes (6): GangInviteService.cs, Start(), Update(), GangInviteService(), AddInvite(), if()

### Community 1145 - "Entity (Community 1145)"
Cohesion: 0.60
Nodes (6): CharacterSetAvatar.cs, CharacterSetAvatar.cs, Perpetuum.RequestHandlers.Characters, if(), HandleRequest(), CharacterSetAvatar

### Community 1146 - "Entity (Community 1146)"
Cohesion: 0.60
Nodes (6): CharacterSetNote.cs, CharacterSetNote.cs, HandleRequest(), if(), CharacterSetNote, Perpetuum.RequestHandlers.Characters

### Community 1343 - "Entity (Community 1343)"
Cohesion: 0.33
Nodes (6): EscortIndustrialDroneAI.cs, ToRetreatIndustrialDroneAI(), Enter(), ToGatheringIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Update()

### Community 1344 - "Entity (Community 1344)"
Cohesion: 0.60
Nodes (6): CollectionExtensions.cs, CollectionExtensions.cs, Perpetuum, foreach(), IsNullOrEmpty(), if()

### Community 1302 - "Entity (Community 1302)"
Cohesion: 0.33
Nodes (6): SizeExtensions.cs, Perpetuum, Point(), GetRandomPosition(), GetCenter(), Ground()

### Community 1301 - "Entity (Community 1301)"
Cohesion: 0.60
Nodes (6): RecordingLogger.cs, RecordingLogger.cs, Perpetuum.Tests.Fakes, lock(), Clear(), Log()

### Community 1303 - "Entity (Community 1303)"
Cohesion: 0.60
Nodes (6): TaskExtensions.cs, TaskExtensions.cs, if(), catch(), LogExceptions(), Perpetuum

### Community 1317 - "Entity (Community 1317)"
Cohesion: 0.33
Nodes (6): CustomRiftConfig.cs, Destination(), CustomRiftConfig(), CustomRiftConfigReader(), if(), GetById()

### Community 1316 - "Entity (Community 1316)"
Cohesion: 0.33
Nodes (6): StrongholdRiftManager.cs, foreach(), Perpetuum.Services.RiftSystem.StrongholdRifts, Update(), return(), if()

### Community 1315 - "Entity (Community 1315)"
Cohesion: 0.33
Nodes (6): EnvironmentalEffectHandler.cs, TryGetWeatherMessage(), Perpetuum.Services.EventServices.EventProcessors, TryGetGameTimeMessage(), GetEffect(), HandleMessage()

### Community 1169 - "Entity (Community 1169)"
Cohesion: 0.60
Nodes (6): CorporationVoteStart.cs, CorporationVoteStart.cs, HandleRequest(), CorporationVoteStart, using(), Perpetuum.RequestHandlers.Corporations

### Community 1168 - "Entity (Community 1168)"
Cohesion: 0.60
Nodes (6): ITaggable.cs, ITaggable.cs, GetTagger(), ITaggable, Tag(), Perpetuum.Units

### Community 1354 - "Entity (Community 1354)"
Cohesion: 0.60
Nodes (6): Ping.cs, Ping.cs, Perpetuum.RequestHandlers, HandleRequest(), Ping, if()

### Community 1355 - "Entity (Community 1355)"
Cohesion: 0.60
Nodes (6): MissionSpotPlace.cs, MissionSpotPlace.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), using(), MissionSpotPlace

### Community 1356 - "Entity (Community 1356)"
Cohesion: 0.60
Nodes (6): ChannelCreate.cs, ChannelCreate.cs, Perpetuum.RequestHandlers.Channels, ChannelCreate(), using(), HandleRequest()

### Community 1304 - "Entity (Community 1304)"
Cohesion: 0.33
Nodes (6): MissionTargetVisitor.cs, Visit_MissionTarget(), Visit_MissionTargetRunsOnZone(), Visit_MissionStructureTarget(), Visit_RandomMissionTarget(), Visit_MissionTargetProduction()

### Community 1379 - "Entity (Community 1379)"
Cohesion: 0.60
Nodes (6): PBSSetEffect.cs, PBSSetEffect.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSSetEffect

### Community 1378 - "Entity (Community 1378)"
Cohesion: 0.60
Nodes (6): SignOut.cs, SignOut.cs, HandleRequest(), SignOut, Perpetuum.RequestHandlers, using()

### Community 1515 - "Entity (Community 1515)"
Cohesion: 0.33
Nodes (6): PBSEnergyWell.cs, SaveToDb(), return(), PBSEnergyWell(), foreach(), if()

### Community 1516 - "Entity (Community 1516)"
Cohesion: 0.60
Nodes (6): PseudoThreat.cs, PseudoThreat.cs, RefreshThreat(), Update(), Perpetuum.Zones.NpcSystem.ThreatManaging, PseudoThreat()

### Community 1215 - "Entity (Community 1215)"
Cohesion: 0.33
Nodes (6): VolumeWrapperContainer.cs, foreach(), if(), PrintDebug(), IsInAssignment(), GetLootItems()

### Community 1214 - "Entity (Community 1214)"
Cohesion: 0.33
Nodes (6): GuardCombatDroneAI.cs, Update(), ToEscortCombatDroneAI(), Enter(), Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToRetreatCombatDroneAI()

### Community 1221 - "Entity (Community 1221)"
Cohesion: 0.33
Nodes (6): DecorHandler.cs, if(), catch(), return(), SetDecor(), DecorHandler()

### Community 1225 - "Entity (Community 1225)"
Cohesion: 0.60
Nodes (6): DefaultSystemContainer.cs, DefaultSystemContainer.cs, Create(), DefaultSystemContainer, return(), Perpetuum.Containers.SystemContainers

### Community 1289 - "Entity (Community 1289)"
Cohesion: 0.60
Nodes (6): ArtifactLoot.cs, ArtifactLoot.cs, IArtifactLoot, GetLootItemBuilder(), ArtifactLoot(), Perpetuum.Zones.Artifacts

### Community 1288 - "Entity (Community 1288)"
Cohesion: 0.33
Nodes (6): RobotTemplateEditorViewModel.cs, foreach(), PopulatePicks(), LoadFromGenxy(), RebuildSlots(), if()

### Community 1287 - "Entity (Community 1287)"
Cohesion: 0.60
Nodes (6): MissionArtifactGenerator.cs, MissionArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), if(), MissionArtifactGenerator()

### Community 1441 - "Entity (Community 1441)"
Cohesion: 0.60
Nodes (6): SetRobotTint.cs, SetRobotTint.cs, HandleRequest(), SetRobotTint, using(), Perpetuum.RequestHandlers

### Community 1382 - "Entity (Community 1382)"
Cohesion: 0.60
Nodes (6): ProductionPrototypeStart.cs, ProductionPrototypeStart.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionPrototypeStart()

### Community 1442 - "Entity (Community 1442)"
Cohesion: 0.60
Nodes (6): CorporationVoteSetTopic.cs, CorporationVoteSetTopic.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations, CorporationVoteSetTopic

### Community 1383 - "Entity (Community 1383)"
Cohesion: 0.60
Nodes (6): StackSelection.cs, StackSelection.cs, StackSelection, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1440 - "Entity (Community 1440)"
Cohesion: 0.60
Nodes (6): TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository.cs, TrainingZoneArtifactRepository, DeleteArtifact(), Perpetuum.Zones.Artifacts.Repositories, InsertArtifact()

### Community 1369 - "Entity (Community 1369)"
Cohesion: 0.60
Nodes (6): LazyLookup.cs, LazyLookup.cs, GetEnumerator(), LazyLookup(), Perpetuum.Collections, Contains()

### Community 1367 - "Entity (Community 1367)"
Cohesion: 0.60
Nodes (6): EquipModule.cs, EquipModule.cs, EquipModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1368 - "Entity (Community 1368)"
Cohesion: 0.33
Nodes (6): ItemTemplate.cs, Validate(), Perpetuum.Items.Templates, Create(), Build(), ToDictionary()

### Community 1132 - "Entity (Community 1132)"
Cohesion: 0.60
Nodes (6): RemoveModule.cs, RemoveModule.cs, RemoveModule(), Perpetuum.RequestHandlers, HandleRequest(), using()

### Community 1131 - "Entity (Community 1131)"
Cohesion: 0.33
Nodes (6): GuardIndustrialDroneAI.cs, Update(), ToRetreatIndustrialDroneAI(), ToEscortIndustrialDroneAI(), Perpetuum.Zones.NpcSystem.AI.IndustrialDrones, Enter()

### Community 1292 - "Entity (Community 1292)"
Cohesion: 0.60
Nodes (6): IRelayStateService.cs, IRelayStateService.cs, Perpetuum.Services.Relay, IRelayStateService, ConfigOnlyAllowAdmins(), SendStateToClient()

### Community 1291 - "Entity (Community 1291)"
Cohesion: 0.33
Nodes (6): BaseReown.cs, while(), using(), HandleRequest(), Perpetuum.RequestHandlers, foreach()

### Community 1462 - "Entity (Community 1462)"
Cohesion: 0.60
Nodes (6): AssemblyLoggerInitializer.cs, AssemblyLoggerInitializer.cs, Perpetuum.Tests.Infrastructure, Install(), if(), lock()

### Community 1463 - "Entity (Community 1463)"
Cohesion: 0.60
Nodes (6): GangInfo.cs, GangInfo.cs, GangInfo(), if(), HandleRequest(), Perpetuum.RequestHandlers.Gangs

### Community 1461 - "Entity (Community 1461)"
Cohesion: 0.33
Nodes (6): PBSProductionFacilityNodeHelper.cs, OnSave(), Perpetuum.Zones.PBS.ProductionNodes, AddToDictionary(), Init(), OnConnectionCreated()

### Community 1481 - "Entity (Community 1481)"
Cohesion: 0.60
Nodes (6): IntrusionUpgradeFacility.cs, IntrusionUpgradeFacility.cs, HandleRequest(), using(), IntrusionUpgradeFacility, Perpetuum.RequestHandlers.Intrusion

### Community 1482 - "Entity (Community 1482)"
Cohesion: 0.33
Nodes (6): ZoneExtensions.Container.cs, FindContainer(), FindContainerOrThrow(), ZoneExtensions, foreach(), Perpetuum.Zones

### Community 1134 - "Entity (Community 1134)"
Cohesion: 0.60
Nodes (6): ProductionLineCalibrate.cs, ProductionLineCalibrate.cs, using(), ProductionLineCalibrate(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1135 - "Entity (Community 1135)"
Cohesion: 0.60
Nodes (6): RobotEmpty.cs, RobotEmpty.cs, RobotEmpty, HandleRequest(), Perpetuum.RequestHandlers, using()

### Community 1432 - "Entity (Community 1432)"
Cohesion: 0.60
Nodes (6): ProductionScaleComponentsAmount.cs, ProductionScaleComponentsAmount.cs, Perpetuum.RequestHandlers.Production, ProductionScaleComponentsAmount(), using(), HandleRequest()

### Community 1433 - "Entity (Community 1433)"
Cohesion: 0.60
Nodes (6): ZoneUploadScanResult.cs, ZoneUploadScanResult.cs, ZoneUploadScanResult(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1434 - "Entity (Community 1434)"
Cohesion: 0.60
Nodes (6): DefaultPropertyModifierReader.cs, DefaultPropertyModifierReader.cs, Init(), GetByDefinition(), Perpetuum.Items, DefaultPropertyModifierReader

### Community 1431 - "Entity (Community 1431)"
Cohesion: 0.60
Nodes (6): CharacterSearch.cs, CharacterSearch.cs, Perpetuum.RequestHandlers.Characters, CharacterSearch, HandleRequest(), if()

### Community 1430 - "Entity (Community 1430)"
Cohesion: 0.60
Nodes (6): Gift.cs, Gift.cs, LootInfo(), Open(), Perpetuum.Items, Gift()

### Community 1158 - "Entity (Community 1158)"
Cohesion: 0.60
Nodes (6): ProductionRepair.cs, ProductionRepair.cs, using(), ProductionRepair(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1159 - "Entity (Community 1159)"
Cohesion: 0.60
Nodes (6): ProductionCPRGForge.cs, ProductionCPRGForge.cs, using(), HandleRequest(), ProductionCPRGForge(), Perpetuum.RequestHandlers.Production

### Community 1438 - "Entity (Community 1438)"
Cohesion: 0.60
Nodes (6): ZoneItemShopBuy.cs, ZoneItemShopBuy.cs, HandleRequest(), ZoneItemShopBuy, using(), Perpetuum.RequestHandlers.Zone

### Community 1436 - "Entity (Community 1436)"
Cohesion: 0.60
Nodes (6): StandingList.cs, StandingList.cs, Perpetuum.RequestHandlers.Standings, if(), HandleRequest(), StandingList()

### Community 1437 - "Entity (Community 1437)"
Cohesion: 0.60
Nodes (6): CompositeArtifactReader.cs, CompositeArtifactReader.cs, CompositeArtifactReader(), Perpetuum.Zones.Artifacts.Repositories, AddReader(), GetArtifacts()

### Community 1248 - "Entity (Community 1248)"
Cohesion: 0.33
Nodes (6): AutoMarketStatisticsViewModel.cs, RefreshAsync(), AutoMarketStatisticsViewModel(), Perpetuum.AdminTool.ViewModels, CanRefresh(), Translate()

### Community 1249 - "Entity (Community 1249)"
Cohesion: 0.60
Nodes (6): SentryTurretIdleAI.cs, SentryTurretIdleAI.cs, Perpetuum.Zones.NpcSystem.AI, if(), ToAggressorAI(), SentryTurretIdleAI()

### Community 1366 - "Entity (Community 1366)"
Cohesion: 0.60
Nodes (6): PBSBreakConnection.cs, PBSBreakConnection.cs, using(), Perpetuum.RequestHandlers.Zone.PBS, HandleRequest(), PBSBreakConnection

### Community 1365 - "Entity (Community 1365)"
Cohesion: 0.33
Nodes (6): ItemPropertyModifier.cs, Modify(), ItemPropertyModifier(), switch(), Create(), if()

### Community 1364 - "Entity (Community 1364)"
Cohesion: 0.60
Nodes (6): ProductionGetCPRGFromLine.cs, ProductionGetCPRGFromLine.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLine()

### Community 1257 - "Entity (Community 1257)"
Cohesion: 0.33
Nodes (6): WallBuilderModule.cs, OnAction(), CreateBeam(), ConsumeAmmo(), Perpetuum.Modules.Terraforming, using()

### Community 1256 - "Entity (Community 1256)"
Cohesion: 0.33
Nodes (6): EnergyTransfererModule.cs, AddProperty(), AcceptVisitor(), OnError(), Perpetuum.Modules, OnAction()

### Community 1255 - "Entity (Community 1255)"
Cohesion: 0.33
Nodes (6): CorporationHandler.cs, Perpetuum.Groups.Corporations, HandleCorporationCommand(), GetOrAddCorporation(), Factory(), switch()

### Community 1231 - "Entity (Community 1231)"
Cohesion: 0.33
Nodes (6): EPBonusEventService.cs, Init(), EPBonusEventService(), if(), Dispose(), using()

### Community 1262 - "Entity (Community 1262)"
Cohesion: 0.60
Nodes (6): CachedTechTreeInfoService.cs, CachedTechTreeInfoService.cs, GetNodes(), GetGroupInfos(), CachedTechTreeInfoService(), Perpetuum.Services.TechTree

### Community 1230 - "Entity (Community 1230)"
Cohesion: 0.33
Nodes (6): PresenceManager.cs, CreatePresence(), PresenceManager(), AddPresence(), if(), foreach()

### Community 1244 - "Entity (Community 1244)"
Cohesion: 0.60
Nodes (6): VolunteerCEOProcessor.cs, VolunteerCEOProcessor.cs, VolunteerCEOProcessor(), Update(), foreach(), Perpetuum.Groups.Corporations

### Community 1245 - "Entity (Community 1245)"
Cohesion: 0.33
Nodes (6): PBSActiveObject.cs, PBSActiveObject(), LazyInitCycleTime(), OnUpdate(), Perpetuum.Zones.PBS, PBSActiveObjectAction()

### Community 1152 - "Entity (Community 1152)"
Cohesion: 0.60
Nodes (6): GetNews.cs, GetNews.cs, Perpetuum.RequestHandlers, HandleRequest(), if(), GetNews

### Community 1151 - "Entity (Community 1151)"
Cohesion: 0.60
Nodes (6): RobotTemplateBuild.cs, RobotTemplateBuild.cs, RobotTemplateBuild(), using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest()

### Community 1240 - "Entity (Community 1240)"
Cohesion: 0.33
Nodes (6): Zone.cs, if(), MeasureUpdate(), foreach(), UpdateSessions(), UpdateUnits()

### Community 1314 - "Entity (Community 1314)"
Cohesion: 0.33
Nodes (6): SessionID.cs, Perpetuum.Services.Sessions, GetHashCode(), if(), int(), ToString()

### Community 1416 - "Entity (Community 1416)"
Cohesion: 0.60
Nodes (6): IUpdateableLayer.cs, IUpdateableLayer.cs, CopyFromStreamToArea(), CopyAreaToByteArray(), Perpetuum.Zones.Terrains, IUpdateableLayer

### Community 1415 - "Entity (Community 1415)"
Cohesion: 0.60
Nodes (6): ITerrain.cs, ITerrain.cs, ITerrain, GetLayerByType(), Perpetuum.Zones.Terrains, GetMaterialLayer()

### Community 1520 - "Entity (Community 1520)"
Cohesion: 0.60
Nodes (6): CorporationDocumentDelete.cs, CorporationDocumentDelete.cs, if(), HandleRequest(), CorporationDocumentDelete, Perpetuum.RequestHandlers.Corporations

### Community 1521 - "Entity (Community 1521)"
Cohesion: 0.60
Nodes (6): App.xaml.cs, App.xaml.cs, if(), Shutdown(), OnStartup(), Perpetuum.AdminTool

### Community 1513 - "Entity (Community 1513)"
Cohesion: 0.33
Nodes (6): RoamingState.cs, Perpetuum.Zones.NpcSystem.Presences.PathFinders, RunTask(), IsAllNotIdle(), Update(), FindNextRoamingPosition()

### Community 1514 - "Entity (Community 1514)"
Cohesion: 0.60
Nodes (6): ExportScriptWindow.xaml.cs, ExportScriptWindow.xaml.cs, Perpetuum.AdminTool.Views, InitializeComponent(), ExportScriptWindow(), OnCloseClick()

### Community 1150 - "Entity (Community 1150)"
Cohesion: 0.60
Nodes (6): GetZoneInfo.cs, GetZoneInfo.cs, HandleRequest(), GetZoneInfo(), GetZoneConfigDictionary(), Perpetuum.RequestHandlers

### Community 1267 - "Entity (Community 1267)"
Cohesion: 0.33
Nodes (6): DestructionSAP.cs, if(), AppendTopScoresToPacket(), GetWinnerCorporationEid(), DestructionSAP(), OnDead()

### Community 1266 - "Entity (Community 1266)"
Cohesion: 0.60
Nodes (6): DelegateLogger.cs, DelegateLogger.cs, _logger(), Perpetuum.Log.Loggers, Log(), DelegateLogger()

### Community 1216 - "Entity (Community 1216)"
Cohesion: 0.60
Nodes (6): RobotSetup.cs, RobotSetup.cs, RobotSetup(), if(), Perpetuum.Robots, foreach()

### Community 1258 - "Entity (Community 1258)"
Cohesion: 0.60
Nodes (6): AreaBombDeployer.cs, AreaBombDeployer.cs, Perpetuum.Deployers, if(), CanDeploy(), AreaBombDeployer()

### Community 1278 - "Entity (Community 1278)"
Cohesion: 0.33
Nodes (6): MissionProcessorGetOptions.cs, GenerateRandomMissionOptions(), GetFinishedAndLastMissions(), GenerateConfigMissionOptions(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetOptionsByRequest()

### Community 1128 - "Entity (Community 1128)"
Cohesion: 0.60
Nodes (6): IntrusionSAPSubmitItem.cs, IntrusionSAPSubmitItem.cs, using(), IntrusionSAPSubmitItem, Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1423 - "Entity (Community 1423)"
Cohesion: 0.60
Nodes (6): INotifyLayerUpdated.cs, INotifyLayerUpdated.cs, Perpetuum.Zones.Terrains, LayerAreaUpdated(), LayerUpdated(), INotifyLayerUpdated

### Community 1424 - "Entity (Community 1424)"
Cohesion: 0.33
Nodes (6): GenxyWriter.cs, WriteHexInteger(), if(), GenxyWriter(), WriteChar(), for()

### Community 1484 - "Entity (Community 1484)"
Cohesion: 0.60
Nodes (6): RobotTemplateRelationRepository.cs, RobotTemplateRelationRepository.cs, while(), LoadAllAsync(), RobotTemplateRelationRepository(), Perpetuum.AdminTool.Templates

### Community 1483 - "Entity (Community 1483)"
Cohesion: 0.60
Nodes (6): DetectionModule.cs, DetectionModule.cs, DetectionModule(), Perpetuum.Modules.EffectModules, AddProperty(), SetupEffect()

### Community 1435 - "Entity (Community 1435)"
Cohesion: 0.60
Nodes (6): RedeemableItemList.cs, RedeemableItemList.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), RedeemableItemList()

### Community 1178 - "Entity (Community 1178)"
Cohesion: 0.60
Nodes (6): FittingPresetList.cs, FittingPresetList.cs, FittingPresetList, SendAllPresetsToCharacter(), HandleRequest(), Perpetuum.RequestHandlers.FittingPreset

### Community 1177 - "Entity (Community 1177)"
Cohesion: 0.60
Nodes (6): MarketTaxChange.cs, MarketTaxChange.cs, MarketTaxChange, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1183 - "Entity (Community 1183)"
Cohesion: 0.60
Nodes (6): AdminCommandData.cs, AdminCommandData.cs, CommandArgs(), AdminCommandData, Create(), Perpetuum.Services.Channels.ChatCommands

### Community 1403 - "Entity (Community 1403)"
Cohesion: 0.60
Nodes (6): Scanner.cs, Scanner.cs, OnMineralScanned(), Factory(), Perpetuum.Zones.Scanning.Scanners, Scanner()

### Community 1402 - "Entity (Community 1402)"
Cohesion: 0.60
Nodes (6): TechTreeGetLogs.cs, TechTreeGetLogs.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, TechTreeGetLogs, if()

### Community 1299 - "Entity (Community 1299)"
Cohesion: 0.60
Nodes (6): SparkExtensionsReader.cs, SparkExtensionsReader.cs, GetAllBySparkID(), foreach(), SparkExtensionsReader, Perpetuum.Services.Sparks

### Community 1298 - "Entity (Community 1298)"
Cohesion: 0.60
Nodes (6): ISeasonService.cs, ISeasonService.cs, OnCharacterLogin(), Perpetuum.Services.Seasons, RecordActivity(), ISeasonService

### Community 1370 - "Entity (Community 1370)"
Cohesion: 0.33
Nodes (6): HarvestingAmountModifierProperty.cs, GetValueByPlantType(), switch(), CalculateValue(), ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties

### Community 1504 - "Entity (Community 1504)"
Cohesion: 0.60
Nodes (6): MaxLockedTargetsProperty.cs, MaxLockedTargetsProperty.cs, if(), Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), MaxLockedTargetsProperty()

### Community 1505 - "Entity (Community 1505)"
Cohesion: 0.60
Nodes (6): ProductionSpawnCPRG.cs, ProductionSpawnCPRG.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), using(), ProductionSpawnCPRG

### Community 1353 - "Entity (Community 1353)"
Cohesion: 0.60
Nodes (6): ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp.cs, ExtensionFreeLockedEp(), HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions

### Community 1352 - "Entity (Community 1352)"
Cohesion: 0.60
Nodes (6): BaseSelect.cs, BaseSelect.cs, Perpetuum.RequestHandlers, BaseSelect, HandleRequest(), using()

### Community 1531 - "Entity (Community 1531)"
Cohesion: 0.60
Nodes (6): ProductionReprocess.cs, ProductionReprocess.cs, using(), Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionReprocess()

### Community 1533 - "Entity (Community 1533)"
Cohesion: 0.60
Nodes (6): YellowPagesSubmit.cs, YellowPagesSubmit.cs, HandleRequest(), YellowPagesSubmit(), Perpetuum.RequestHandlers.Corporations.YellowPages, if()

### Community 1532 - "Entity (Community 1532)"
Cohesion: 0.60
Nodes (6): MassMailOpen.cs, MassMailOpen.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MassMailOpen

### Community 1324 - "Entity (Community 1324)"
Cohesion: 0.60
Nodes (6): DirectionalScannerAmmo.cs, DirectionalScannerAmmo.cs, AcceptVisitor(), DirectionalScannerAmmo, Perpetuum.Zones.Scanning.Ammos, if()

### Community 1392 - "Entity (Community 1392)"
Cohesion: 0.60
Nodes (6): AccountCreate.cs, AccountCreate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), if(), AccountCreate()

### Community 1391 - "Entity (Community 1391)"
Cohesion: 0.60
Nodes (6): SocketExtensions.cs, SocketExtensions.cs, catch(), fixed(), SetKeepAlive(), Perpetuum.Network

### Community 1404 - "Entity (Community 1404)"
Cohesion: 0.60
Nodes (6): TransportAssignmentCancel.cs, TransportAssignmentCancel.cs, using(), TransportAssignmentCancel, HandleRequest(), Perpetuum.RequestHandlers.TransportAssignments

### Community 1405 - "Entity (Community 1405)"
Cohesion: 0.60
Nodes (6): ZoneClearLayer.cs, ZoneClearLayer.cs, ZoneClearLayer, Perpetuum.RequestHandlers.Zone, HandleRequest(), switch()

### Community 1495 - "Entity (Community 1495)"
Cohesion: 0.60
Nodes (6): Artifact.cs, Artifact.cs, Artifact(), ToDictionary(), ToString(), Perpetuum.Zones.Artifacts

### Community 1494 - "Entity (Community 1494)"
Cohesion: 0.60
Nodes (6): CorporationDocumentTransfer.cs, CorporationDocumentTransfer.cs, Perpetuum.RequestHandlers.Corporations, using(), HandleRequest(), CorporationDocumentTransfer

### Community 1300 - "Entity (Community 1300)"
Cohesion: 0.33
Nodes (6): SparkTeleportRepository.cs, if(), CreateFromRecord(), PerpetuumException(), SparkTeleportRepository(), NotImplementedException()

### Community 1157 - "Entity (Community 1157)"
Cohesion: 0.60
Nodes (6): ZoneClearWalls.cs, ZoneClearWalls.cs, if(), ZoneClearWalls, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1232 - "Entity (Community 1232)"
Cohesion: 0.60
Nodes (6): RandomFlockReader.cs, RandomFlockReader.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockReader, GetByPresence(), Init()

### Community 1250 - "Entity (Community 1250)"
Cohesion: 0.33
Nodes (6): ItemInfo.cs, GetHashCode(), ToDictionary(), ToString(), randomQuantity(), Perpetuum.Items

### Community 1286 - "Entity (Community 1286)"
Cohesion: 0.33
Nodes (6): DamageProcessor.cs, DamageProcessor(), OnRequipUnit(), ProcessDamage(), lock(), if()

### Community 1500 - "Entity (Community 1500)"
Cohesion: 0.60
Nodes (6): IPresenceConfigurationReader.cs, IPresenceConfigurationReader.cs, GetAll(), Get(), Perpetuum.Zones.NpcSystem.Presences, IPresenceConfigurationReader

### Community 1499 - "Entity (Community 1499)"
Cohesion: 0.60
Nodes (6): MailMoveToFolder.cs, MailMoveToFolder.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), using(), MailMoveToFolder

### Community 1318 - "Entity (Community 1318)"
Cohesion: 0.33
Nodes (6): RelicLoot.cs, RelicLootItems(), if(), RelicLoot(), RelicLootGenerator(), GetLootItemBuilder()

### Community 1323 - "Entity (Community 1323)"
Cohesion: 0.33
Nodes (6): DynamicCalibrationProgram.cs, OnInsertToDb(), GetDynamicTemplateDefinition(), IsDefinitionDynamic(), CheckTargetForForgeAndThrowIfFailed(), Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 1322 - "Entity (Community 1322)"
Cohesion: 0.60
Nodes (6): ICharacterExtensions.cs, ICharacterExtensions.cs, Remove(), ICharacterExtensions, Get(), Perpetuum.Services.ExtensionService

### Community 1189 - "Entity (Community 1189)"
Cohesion: 0.60
Nodes (6): CorporationHangarLogSet.cs, CorporationHangarLogSet.cs, HandleRequest(), CorporationHangarLogSet, using(), Perpetuum.RequestHandlers.Corporations

### Community 1188 - "Entity (Community 1188)"
Cohesion: 0.60
Nodes (6): CorporationHangarFolderSectionCreate.cs, CorporationHangarFolderSectionCreate.cs, Perpetuum.RequestHandlers.Corporations, CorporationHangarFolderSectionCreate(), using(), HandleRequest()

### Community 1191 - "Entity (Community 1191)"
Cohesion: 0.60
Nodes (6): MassMailDelete.cs, MassMailDelete.cs, using(), Perpetuum.RequestHandlers.Mails, MassMailDelete, HandleRequest()

### Community 1193 - "Entity (Community 1193)"
Cohesion: 0.60
Nodes (6): PbsReimburseRequestHander.cs, PbsReimburseRequestHander.cs, Perpetuum.RequestHandlers, if(), SendReimburseInfo(), HandleRequest()

### Community 1192 - "Entity (Community 1192)"
Cohesion: 0.60
Nodes (6): CorporationHangarSetName.cs, CorporationHangarSetName.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, using(), CorporationHangarSetName

### Community 1194 - "Entity (Community 1194)"
Cohesion: 0.60
Nodes (6): StrongholdTeleportTargetHelper.cs, StrongholdTeleportTargetHelper.cs, Perpetuum.Zones.Teleporting, foreach(), GetStrongholdTargets(), StrongholdTeleportTargetHelper()

### Community 1488 - "Entity (Community 1488)"
Cohesion: 0.60
Nodes (6): AutoMarketTradeListRow.cs, AutoMarketTradeListRow.cs, OnCreateSellOrdersChanged(), Perpetuum.AdminTool.AutoMarket, OnCreateBuybackOrdersChanged(), OnAmountChanged()

### Community 1363 - "Entity (Community 1363)"
Cohesion: 0.60
Nodes (6): NpcListSafeSpawnPoint.cs, NpcListSafeSpawnPoint.cs, Perpetuum.RequestHandlers.Zone.NpcSafeSpawnPoints, NpcListSafeSpawnPoint, SendSafeSpawnPoints(), HandleRequest()

### Community 1362 - "Entity (Community 1362)"
Cohesion: 0.60
Nodes (6): ExtensionCategoryList.cs, ExtensionCategoryList.cs, Perpetuum.RequestHandlers.Extensions, ExtensionCategoryList(), HandleRequest(), LoadExtensionCategories()

### Community 1376 - "Entity (Community 1376)"
Cohesion: 0.33
Nodes (6): RetreatCombatDroneAI.cs, Perpetuum.Zones.NpcSystem.AI.CombatDrones, ToEscortCombatDroneAI(), Update(), Enter(), ToRetreatCombatDroneAI()

### Community 1377 - "Entity (Community 1377)"
Cohesion: 0.60
Nodes (6): SelectActiveRobot.cs, SelectActiveRobot.cs, HandleRequest(), Perpetuum.RequestHandlers, using(), SelectActiveRobot()

### Community 1144 - "Entity (Community 1144)"
Cohesion: 0.60
Nodes (6): GoodiePackRedeem.cs, GoodiePackRedeem.cs, using(), GoodiePackRedeem(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1395 - "Entity (Community 1395)"
Cohesion: 0.33
Nodes (6): ContainerAccessChecker.cs, Perpetuum.Containers, IContainerAccessChecker, switch(), CheckDockedState(), Create()

### Community 1396 - "Entity (Community 1396)"
Cohesion: 0.60
Nodes (6): IPropertyModifierCollection.cs, IPropertyModifierCollection.cs, GetPropertyModifier(), IPropertyModifierCollection, TryGetPropertyModifier(), Perpetuum.Items

### Community 1153 - "Entity (Community 1153)"
Cohesion: 0.60
Nodes (6): ProximityProbeSetName.cs, ProximityProbeSetName.cs, HandleRequest(), ProximityProbeSetName(), using(), Perpetuum.RequestHandlers

### Community 1360 - "Entity (Community 1360)"
Cohesion: 0.60
Nodes (6): ChannelLeave.cs, ChannelLeave.cs, ChannelLeave(), if(), Perpetuum.RequestHandlers.Channels, HandleRequest()

### Community 1358 - "Entity (Community 1358)"
Cohesion: 0.60
Nodes (6): ExtensionFreeAllLockedEpByCommand.cs, ExtensionFreeAllLockedEpByCommand.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), using(), ExtensionFreeAllLockedEpByCommand()

### Community 1359 - "Entity (Community 1359)"
Cohesion: 0.60
Nodes (6): MissionStartFromZone.cs, MissionStartFromZone.cs, MissionStartFromZone(), Perpetuum.RequestHandlers.Zone, using(), HandleRequest()

### Community 1133 - "Entity (Community 1133)"
Cohesion: 0.60
Nodes (6): IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus.cs, IntrusionSiteSetEffectBonus, using(), Perpetuum.RequestHandlers.Intrusion, HandleRequest()

### Community 1408 - "Entity (Community 1408)"
Cohesion: 0.60
Nodes (6): TrainingRewardRepository.cs, TrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, TrainingRewardRepository(), TrainingReward(), GetAllRewards()

### Community 1409 - "Entity (Community 1409)"
Cohesion: 0.60
Nodes (6): TrainingRewardBuilder.cs, TrainingRewardBuilder.cs, if(), Build(), TrainingRewardBuilder(), Perpetuum.Zones.Training.Reward

### Community 1341 - "Entity (Community 1341)"
Cohesion: 0.33
Nodes (6): TurretAI.cs, ToActiveAI(), Enter(), Perpetuum.Zones.NpcSystem.AI, Update(), TurretAI()

### Community 1340 - "Entity (Community 1340)"
Cohesion: 0.60
Nodes (6): MarketAveragePriceEntry.cs, MarketAveragePriceEntry.cs, if(), Perpetuum.Services.MarketEngine, LoadAveragePrice(), MarketAveragePriceEntry()

### Community 1328 - "Entity (Community 1328)"
Cohesion: 0.33
Nodes (6): AutoMarketRepository.cs, AutoMarketRepository(), if(), using(), while(), new()

### Community 1164 - "Entity (Community 1164)"
Cohesion: 0.33
Nodes (6): MineralLayerVisitor.cs, VisitGravelLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, LayerVisitor, VisitLiquidLayer(), MineralLayerVisitor

### Community 1163 - "Entity (Community 1163)"
Cohesion: 0.60
Nodes (6): FiniteStateMachine.cs, FiniteStateMachine.cs, Perpetuum.StateMachines, ChangeState(), FiniteStateMachine, Update()

### Community 1162 - "Entity (Community 1162)"
Cohesion: 0.60
Nodes (6): PBSFeedableInfo.cs, PBSFeedableInfo.cs, HandleRequest(), if(), Perpetuum.RequestHandlers.Zone.PBS, PBSFeedableInfo

### Community 1459 - "Entity (Community 1459)"
Cohesion: 0.60
Nodes (6): OneTileScannerAmmo.cs, OneTileScannerAmmo.cs, if(), Perpetuum.Zones.Scanning.Ammos, OneTileScannerAmmo, AcceptVisitor()

### Community 1457 - "Entity (Community 1457)"
Cohesion: 0.60
Nodes (6): ITeleportStrategy.cs, ITeleportStrategy.cs, ITeleportStrategyFactories, DoTeleport(), ITeleportStrategy, Perpetuum.Zones.Teleporting.Strategies

### Community 1458 - "Entity (Community 1458)"
Cohesion: 0.60
Nodes (6): TileScannerAmmo.cs, TileScannerAmmo.cs, Perpetuum.Zones.Scanning.Ammos, TileScannerAmmo(), if(), AcceptVisitor()

### Community 1460 - "Entity (Community 1460)"
Cohesion: 0.33
Nodes (6): WallHealerDeployer.cs, DecreaseMedicineAmount(), InitMedicine(), WallHealerDeployer(), if(), return()

### Community 1206 - "Entity (Community 1206)"
Cohesion: 0.33
Nodes (6): ObjectCacheExtensions.cs, HandleRemovedCacheItem(), DateTimeOffset(), Clear(), Perpetuum, foreach()

### Community 1205 - "Entity (Community 1205)"
Cohesion: 0.33
Nodes (6): MobileWorldTeleport.cs, AcceptVisitor(), Perpetuum.Zones.Teleporting, GetTeleportDescriptions(), ToDictionary(), Activate()

### Community 1530 - "Entity (Community 1530)"
Cohesion: 0.33
Nodes (6): NewItemRepository.cs, IN(), LoadAsync(), Perpetuum.AdminTool.NewItem, LoadCloneExtendedAsync(), for()

### Community 1470 - "Entity (Community 1470)"
Cohesion: 0.60
Nodes (6): ZoneNpcFlockSetParameter.cs, ZoneNpcFlockSetParameter.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), if(), ZoneNpcFlockSetParameter

### Community 1469 - "Entity (Community 1469)"
Cohesion: 0.60
Nodes (6): ArtifactScannerAmmo.cs, ArtifactScannerAmmo.cs, ArtifactScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, if(), AcceptVisitor()

### Community 1381 - "Entity (Community 1381)"
Cohesion: 0.33
Nodes (6): Behavior.cs, Create(), Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledTurretBehavior(), switch(), AggressiveBehavior()

### Community 1380 - "Entity (Community 1380)"
Cohesion: 0.60
Nodes (6): RobotTemplatesModule.cs, RobotTemplatesModule.cs, RobotTemplatesModule, CachedRobotTemplateReader(), Perpetuum.Bootstrapper.Modules, Load()

### Community 1190 - "Entity (Community 1190)"
Cohesion: 0.60
Nodes (6): GlobalTimer.cs, GlobalTimer.cs, GlobalTimer(), IsPassed(), Perpetuum.Timers, if()

### Community 1492 - "Entity (Community 1492)"
Cohesion: 0.33
Nodes (6): EquipmentSetRepository.cs, Perpetuum.AdminTool.EquipmentSets, LoadMembersAsync(), LoadAggregateFieldsAsync(), LoadAllSetsAsync(), LoadThresholdsAsync()

### Community 1493 - "Entity (Community 1493)"
Cohesion: 0.60
Nodes (6): Threat.cs, Threat.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, Multiply(), ToString(), Threat()

### Community 1313 - "Entity (Community 1313)"
Cohesion: 0.60
Nodes (6): DiscordIntegrationHandler.cs, DiscordIntegrationHandler.cs, Perpetuum.Services.EventServices.EventProcessors, if(), DiscordIntegrationHandler(), HandleMessage()

### Community 1312 - "Entity (Community 1312)"
Cohesion: 0.60
Nodes (6): FriendInfo.cs, FriendInfo.cs, FriendInfo(), Perpetuum.Services.Social, ToString(), ToDictionary()

### Community 1311 - "Entity (Community 1311)"
Cohesion: 0.60
Nodes (6): AffectOutpostStability.cs, AffectOutpostStability.cs, Perpetuum.Services.EventServices.EventProcessors, HandleMessage(), if(), AffectOutpostStability()

### Community 1357 - "Entity (Community 1357)"
Cohesion: 0.60
Nodes (6): RemoveMissionStructure.cs, RemoveMissionStructure.cs, HandleRequest(), using(), RemoveMissionStructure, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1421 - "Entity (Community 1421)"
Cohesion: 0.33
Nodes (6): Layer.cs, OnUpdating(), OnUpdated(), Layer(), OnAreaUpdated(), for()

### Community 1419 - "Entity (Community 1419)"
Cohesion: 0.60
Nodes (6): RecordingLoggerTests.cs, RecordingLoggerTests.cs, Perpetuum.Tests.Unit, RecordingLoggerTests(), Info_is_recorded(), Exception_is_recorded_as_an_exception_event()

### Community 1420 - "Entity (Community 1420)"
Cohesion: 0.33
Nodes (6): PassableMapBuilder.cs, Perpetuum.Zones.Terrains, while(), Generate(), Build(), IsPassable()

### Community 1207 - "Entity (Community 1207)"
Cohesion: 0.33
Nodes (6): DataRecordExtensions.cs, return(), GetNames(), for(), if(), ToEnumerable()

### Community 1290 - "Entity (Community 1290)"
Cohesion: 0.33
Nodes (6): Wallet.cs, OnCommited(), Wallet(), Perpetuum.Wallets, GetBalance(), ToString()

### Community 1342 - "Entity (Community 1342)"
Cohesion: 0.60
Nodes (6): GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog.cs, GetIntrusionMySitesLog, HandleRequest(), if(), Perpetuum.RequestHandlers.Intrusion

### Community 1422 - "Entity (Community 1422)"
Cohesion: 0.60
Nodes (6): ValidateMissionObjectLocations.cs, ValidateMissionObjectLocations.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, foreach(), if(), ValidateMissionObjectLocations()

### Community 1439 - "Entity (Community 1439)"
Cohesion: 0.33
Nodes (6): PBSGetTerritories.cs, foreach(), HandleRequest(), GenerateTerritoryDictionary(), Perpetuum.RequestHandlers.Zone.PBS, PBSGetTerritories

### Community 1270 - "Entity (Community 1270)"
Cohesion: 0.60
Nodes (6): DefinitionConfig.cs, DefinitionConfig.cs, if(), ToDictionary(), DefinitionConfig(), Perpetuum.EntityFramework

### Community 1201 - "Entity (Community 1201)"
Cohesion: 0.33
Nodes (6): ProcessManager.cs, catch(), StopProcess(), foreach(), if(), ProcessManager()

### Community 1361 - "Entity (Community 1361)"
Cohesion: 0.33
Nodes (6): PriceCalculator.cs, Visit(), PriceCalculator(), foreach(), if(), ItemPriceHelper()

### Community 1274 - "Entity (Community 1274)"
Cohesion: 0.33
Nodes (6): MissionProcessorDeliverMission.cs, PerpetuumException(), Perpetuum.Services.MissionEngine.MissionProcessorObjects, DeliverSingleMission(), GenerateDeliveryHelpers(), DeliverMissionByRequest()

### Community 1170 - "Entity (Community 1170)"
Cohesion: 0.60
Nodes (6): MineralScanResultCreateItem.cs, MineralScanResultCreateItem.cs, HandleRequest(), using(), MineralScanResultCreateItem, Perpetuum.RequestHandlers

### Community 1456 - "Entity (Community 1456)"
Cohesion: 0.60
Nodes (6): LongToForegroundConverter.cs, LongToForegroundConverter.cs, LongToForegroundConverter, ConvertBack(), Convert(), Perpetuum.AdminTool.Common

### Community 1455 - "Entity (Community 1455)"
Cohesion: 0.60
Nodes (6): ProductionInsuranceDelete.cs, ProductionInsuranceDelete.cs, Perpetuum.RequestHandlers.Production, if(), ProductionInsuranceDelete(), HandleRequest()

### Community 1282 - "Entity (Community 1282)"
Cohesion: 0.33
Nodes (6): StackTo.cs, foreach(), StackTo, Perpetuum.RequestHandlers, catch(), HandleRequest()

### Community 1283 - "Entity (Community 1283)"
Cohesion: 0.33
Nodes (6): AlarmSwitch.cs, foreach(), if(), AlarmSwitch(), RegisteredPlayer(), OnPeriodOver()

### Community 1446 - "Entity (Community 1446)"
Cohesion: 0.60
Nodes (6): RandomWalkableOnCircle.cs, RandomWalkableOnCircle.cs, GetRandomPos(), RandomWalkableOnCircle(), Perpetuum.Zones.Finders.PositionFinders, CheckResult()

### Community 1254 - "Entity (Community 1254)"
Cohesion: 0.60
Nodes (6): DelegateLogEventFormatter.cs, DelegateLogEventFormatter.cs, _formater(), Format(), DelegateLogEventFormatter(), Perpetuum.Log.Formatters

### Community 1310 - "Entity (Community 1310)"
Cohesion: 0.60
Nodes (6): SocialService.cs, SocialService.cs, GetCharacterSocial(), SocialService, Perpetuum.Services.Social, if()

### Community 1179 - "Entity (Community 1179)"
Cohesion: 0.60
Nodes (6): MarketCleanUp.cs, MarketCleanUp.cs, MarketCleanUp(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 1774 - "Entity (Community 1774)"
Cohesion: 0.70
Nodes (5): CorporationMember.cs, CorporationMember.cs, ToDictionary(), Perpetuum.Groups.Corporations, CorporationMember

### Community 1775 - "Entity (Community 1775)"
Cohesion: 0.70
Nodes (5): CorporationAcceptApplication.cs, CorporationAcceptApplication.cs, Perpetuum.RequestHandlers.Corporations, CorporationAcceptApplication, HandleRequest()

### Community 1777 - "Entity (Community 1777)"
Cohesion: 0.70
Nodes (5): TransportAssignmentList.cs, TransportAssignmentList.cs, HandleRequest(), TransportAssignmentList, Perpetuum.RequestHandlers.TransportAssignments

### Community 1776 - "Entity (Community 1776)"
Cohesion: 0.40
Nodes (5): CorporationApplication.cs, CorporationApplication(), ToDictionary(), GetAllByCorporation(), ConvertTo()

### Community 1656 - "Entity (Community 1656)"
Cohesion: 0.70
Nodes (5): PlantInfoExtensions.cs, PlantInfoExtensions.cs, foreach(), CountPlants(), Perpetuum.Zones.Terrains.Materials.Plants.ExtensionsMethods

### Community 1654 - "Entity (Community 1654)"
Cohesion: 0.70
Nodes (5): SparkTeleportList.cs, SparkTeleportList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkTeleportList()

### Community 1653 - "Entity (Community 1653)"
Cohesion: 0.40
Nodes (5): EquipmentSetsViewModel.cs, foreach(), catch(), SetStatus(), if()

### Community 1655 - "Entity (Community 1655)"
Cohesion: 0.70
Nodes (5): IPlantHarvester.cs, IPlantHarvester.cs, IPlantHarvester, Perpetuum.Zones.Terrains.Materials.Plants.Harvesters, HarvestPlant()

### Community 1895 - "Entity (Community 1895)"
Cohesion: 0.70
Nodes (5): IRiftManager.cs, IRiftManager.cs, Update(), Perpetuum.Services.RiftSystem, IRiftManager

### Community 1898 - "Entity (Community 1898)"
Cohesion: 0.40
Nodes (5): ItemScannerModule.cs, GetProbability(), OnTargetScanned(), OnAction(), if()

### Community 1896 - "Entity (Community 1896)"
Cohesion: 0.40
Nodes (5): LargeHarvesterModule.cs, foreach(), OnGathererMaterial(), using(), GenerateHeat()

### Community 1897 - "Entity (Community 1897)"
Cohesion: 0.70
Nodes (5): IMineralNodeGenerator.cs, IMineralNodeGenerator.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, IMineralNodeGenerator, Generate()

### Community 1899 - "Entity (Community 1899)"
Cohesion: 0.40
Nodes (5): PathMovement.cs, Start(), Update(), Perpetuum.Zones.Movements, foreach()

### Community 2022 - "Entity (Community 2022)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRetreatProperty.cs, RemoteCommandTranslatorRetreatProperty.cs, CalculateValue(), RemoteCommandTranslatorRetreatProperty(), Perpetuum.Modules.ModuleProperties

### Community 2019 - "Entity (Community 2019)"
Cohesion: 0.70
Nodes (5): CorporationInfoFlushCache.cs, CorporationInfoFlushCache.cs, HandleRequest(), CorporationInfoFlushCache, Perpetuum.RequestHandlers.Corporations

### Community 2018 - "Entity (Community 2018)"
Cohesion: 0.70
Nodes (5): IArgument.cs, IArgument.cs, Check(), IArgument, Perpetuum

### Community 2021 - "Entity (Community 2021)"
Cohesion: 0.70
Nodes (5): ProductionRepairQuery.cs, ProductionRepairQuery.cs, Perpetuum.RequestHandlers.Production, ProductionRepairQuery(), HandleRequest()

### Community 2020 - "Entity (Community 2020)"
Cohesion: 0.70
Nodes (5): CorporationInfo.cs, CorporationInfo.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationInfo

### Community 1740 - "Entity (Community 1740)"
Cohesion: 0.70
Nodes (5): GetIntrusionStabilityLog.cs, GetIntrusionStabilityLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionStabilityLog()

### Community 1741 - "Entity (Community 1741)"
Cohesion: 0.70
Nodes (5): GetIntrusionLog.cs, GetIntrusionLog.cs, Perpetuum.RequestHandlers.Intrusion, HandleRequest(), GetIntrusionLog()

### Community 1738 - "Entity (Community 1738)"
Cohesion: 0.70
Nodes (5): MailNewCount.cs, MailNewCount.cs, Perpetuum.RequestHandlers.Mails, HandleRequest(), MailNewCount

### Community 1739 - "Entity (Community 1739)"
Cohesion: 0.70
Nodes (5): GetStabilityBonusThresholds.cs, GetStabilityBonusThresholds.cs, HandleRequest(), GetStabilityBonusThresholds, Perpetuum.RequestHandlers.Intrusion

### Community 1891 - "Entity (Community 1891)"
Cohesion: 0.70
Nodes (5): SAPInfo.cs, SAPInfo.cs, SAPInfo(), ToString(), Perpetuum.Zones.Intrusion

### Community 1894 - "Entity (Community 1894)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty.cs, RemoteCommandTranslatorDamageProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1893 - "Entity (Community 1893)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty.cs, RemoteCommandTranslatorHarvestingAmountProperty(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 1892 - "Entity (Community 1892)"
Cohesion: 0.40
Nodes (5): AssaultRemoteControllerModule.cs, Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu(), if()

### Community 1976 - "Entity (Community 1976)"
Cohesion: 0.40
Nodes (5): ConstructionModule.cs, OnAction(), ConsumeAmmo(), if(), Perpetuum.Zones.PBS

### Community 1973 - "Entity (Community 1973)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressRequestMessage.cs, GetExternalIPAddressRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, GetExternalIPAddressRequestMessage, ToXml()

### Community 1972 - "Entity (Community 1972)"
Cohesion: 0.70
Nodes (5): CorporationHangarListOnBase.cs, CorporationHangarListOnBase.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarListOnBase

### Community 1974 - "Entity (Community 1974)"
Cohesion: 0.70
Nodes (5): RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity.cs, RobotTemplateEditorEntity, EntityAttributeFlags(), Perpetuum.AdminTool.Templates

### Community 1975 - "Entity (Community 1975)"
Cohesion: 0.70
Nodes (5): GetGenericPortMappingEntry.cs, GetGenericPortMappingEntry.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, GetGenericPortMappingEntry()

### Community 1980 - "Entity (Community 1980)"
Cohesion: 0.70
Nodes (5): Request.cs, Request.cs, ZoneRequest(), Request, Perpetuum.Host.Requests

### Community 1977 - "Entity (Community 1977)"
Cohesion: 0.70
Nodes (5): CorporationDocumentList.cs, CorporationDocumentList.cs, CorporationDocumentList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1978 - "Entity (Community 1978)"
Cohesion: 0.70
Nodes (5): GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage.cs, GetSpecificPortMappingEntryRequestMessage(), Open.Nat.Upnp.Messages.Requests, ToXml()

### Community 1979 - "Entity (Community 1979)"
Cohesion: 0.70
Nodes (5): CorporationBulletinNewEntries.cs, CorporationBulletinNewEntries.cs, HandleRequest(), CorporationBulletinNewEntries(), Perpetuum.RequestHandlers.Corporations

### Community 1731 - "Entity (Community 1731)"
Cohesion: 0.70
Nodes (5): RequestHandlersModule.cs, RequestHandlersModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RequestHandlersModule

### Community 1728 - "Entity (Community 1728)"
Cohesion: 0.40
Nodes (5): ProductionComponentCollector.cs, Perpetuum.Services.ProductionEngine, if(), Factory(), Collect()

### Community 1729 - "Entity (Community 1729)"
Cohesion: 0.70
Nodes (5): RequiresGameRootFactAttribute.cs, RequiresGameRootFactAttribute.cs, Perpetuum.Tests.Integration.Infrastructure, RequiresGameRootFactAttribute(), if()

### Community 1730 - "Entity (Community 1730)"
Cohesion: 0.40
Nodes (5): BaseSetDockingRights.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1649 - "Entity (Community 1649)"
Cohesion: 0.70
Nodes (5): CreatePortMappingRequestMessage.cs, CreatePortMappingRequestMessage.cs, Open.Nat.Upnp.Messages.Requests, CreatePortMappingRequestMessage(), ToXml()

### Community 1647 - "Entity (Community 1647)"
Cohesion: 0.70
Nodes (5): ICoreRecharger.cs, ICoreRecharger.cs, Perpetuum.Units, ICoreRecharger, RechargeCore()

### Community 1648 - "Entity (Community 1648)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultCorporations.cs, GetStandingForDefaultCorporations.cs, HandleRequest(), Perpetuum.RequestHandlers.Standings, GetStandingForDefaultCorporations()

### Community 1646 - "Entity (Community 1646)"
Cohesion: 0.70
Nodes (5): ReloadStandingForCharacter.cs, ReloadStandingForCharacter.cs, ReloadStandingForCharacter(), HandleRequest(), Perpetuum.RequestHandlers.Standings

### Community 1539 - "Entity (Community 1539)"
Cohesion: 0.40
Nodes (5): CategoryFlagsHierarchy.cs, while(), if(), BuildRoots(), Perpetuum.AdminTool.Entities

### Community 1540 - "Entity (Community 1540)"
Cohesion: 0.40
Nodes (5): VolunteerCEOService.cs, GetExpiredVolunteers(), if(), VolunteerCEOService(), SendVolunteerStatusToMembers()

### Community 1538 - "Entity (Community 1538)"
Cohesion: 0.40
Nodes (5): VolunteerCEORepository.cs, VolunteerCEORepository(), GetAll(), PerpetuumException(), if()

### Community 1537 - "Entity (Community 1537)"
Cohesion: 0.70
Nodes (5): CorporationHangarRentPrice.cs, CorporationHangarRentPrice.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationHangarRentPrice

### Community 1595 - "Entity (Community 1595)"
Cohesion: 0.70
Nodes (5): BindingProxy.cs, BindingProxy.cs, CreateInstanceCore(), BindingProxy, Perpetuum.AdminTool.Common

### Community 1594 - "Entity (Community 1594)"
Cohesion: 0.70
Nodes (5): ExtensionPoints.cs, ExtensionPoints.cs, Perpetuum.Services.ExtensionService, GetNominalExtensionPoints(), ExtensionPoints

### Community 1596 - "Entity (Community 1596)"
Cohesion: 0.70
Nodes (5): AlarmStart.cs, AlarmStart.cs, AlarmStart, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1597 - "Entity (Community 1597)"
Cohesion: 0.70
Nodes (5): PackageItemRow.cs, PackageItemRow.cs, Perpetuum.AdminTool.Packages, OnSelectedPickItemChanged(), if()

### Community 1736 - "Entity (Community 1736)"
Cohesion: 0.70
Nodes (5): MassMailList.cs, MassMailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MassMailList

### Community 1735 - "Entity (Community 1735)"
Cohesion: 0.40
Nodes (5): MarketCreateBuyOrder.cs, using(), Perpetuum.RequestHandlers.Markets, PerpetuumException(), HandleRequest()

### Community 1737 - "Entity (Community 1737)"
Cohesion: 0.70
Nodes (5): MailSend.cs, MailSend.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailSend

### Community 1756 - "Entity (Community 1756)"
Cohesion: 0.70
Nodes (5): CorporationCancelLeave.cs, CorporationCancelLeave.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationCancelLeave()

### Community 1757 - "Entity (Community 1757)"
Cohesion: 0.70
Nodes (5): CorporationBulletinList.cs, CorporationBulletinList.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationBulletinList()

### Community 1759 - "Entity (Community 1759)"
Cohesion: 0.70
Nodes (5): MarketGlobalAveragePrices.cs, MarketGlobalAveragePrices.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGlobalAveragePrices()

### Community 1758 - "Entity (Community 1758)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDelete.cs, CorporationBulletinDelete.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinDelete()

### Community 1659 - "Entity (Community 1659)"
Cohesion: 0.70
Nodes (5): AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView.xaml.cs, AutoMarketRawMaterialsView(), Perpetuum.AdminTool.Views, InitializeComponent()

### Community 1657 - "Entity (Community 1657)"
Cohesion: 0.70
Nodes (5): ServerShutDownState.cs, ServerShutDownState.cs, Perpetuum.RequestHandlers, HandleRequest(), ServerShutDownState()

### Community 1658 - "Entity (Community 1658)"
Cohesion: 0.70
Nodes (5): OreLayer.cs, OreLayer.cs, AcceptVisitor(), OreLayer(), Perpetuum.Zones.Terrains.Materials.Minerals

### Community 1987 - "Entity (Community 1987)"
Cohesion: 0.40
Nodes (5): TechTreeUnlock.cs, foreach(), using(), Perpetuum.RequestHandlers.TechTree, HandleRequest()

### Community 1989 - "Entity (Community 1989)"
Cohesion: 0.70
Nodes (5): CorporationBulletinEntry.cs, CorporationBulletinEntry.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationBulletinEntry()

### Community 1990 - "Entity (Community 1990)"
Cohesion: 0.70
Nodes (5): CorporationApply.cs, CorporationApply.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationApply()

### Community 1986 - "Entity (Community 1986)"
Cohesion: 0.70
Nodes (5): ItemCount.cs, ItemCount.cs, HandleRequest(), ItemCount(), Perpetuum.RequestHandlers

### Community 1988 - "Entity (Community 1988)"
Cohesion: 0.70
Nodes (5): MailList.cs, MailList.cs, HandleRequest(), Perpetuum.RequestHandlers.Mails, MailList

### Community 1985 - "Entity (Community 1985)"
Cohesion: 0.40
Nodes (5): RobotTemplateUpdate.cs, using(), Perpetuum.RequestHandlers.RobotTemplates, HandleRequest(), SendRobotTemplateListWhenTransactionCompleted()

### Community 1726 - "Entity (Community 1726)"
Cohesion: 0.70
Nodes (5): IBuilder.cs, IBuilder.cs, Build(), IBuilder, Perpetuum.Builders

### Community 1727 - "Entity (Community 1727)"
Cohesion: 0.70
Nodes (5): ByteArrayExtensions.cs, ByteArrayExtensions.cs, Perpetuum, if(), return()

### Community 1725 - "Entity (Community 1725)"
Cohesion: 0.40
Nodes (5): Mill.cs, if(), foreach(), EndMassProduction(), return()

### Community 1697 - "Entity (Community 1697)"
Cohesion: 0.70
Nodes (5): CharacterGetZoneInfo.cs, CharacterGetZoneInfo.cs, Perpetuum.RequestHandlers.Characters, CharacterGetZoneInfo, HandleRequest()

### Community 1694 - "Entity (Community 1694)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterList.cs, CorporationDocumentRegisterList.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentRegisterList, HandleRequest()

### Community 1695 - "Entity (Community 1695)"
Cohesion: 0.70
Nodes (5): CorporationGetMyInfo.cs, CorporationGetMyInfo.cs, CorporationGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1696 - "Entity (Community 1696)"
Cohesion: 0.70
Nodes (5): CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService.cs, CleanUpPayingCustomersService, Update(), Perpetuum.Services.ExtensionService

### Community 1844 - "Entity (Community 1844)"
Cohesion: 0.70
Nodes (5): ITrainingRewardRepository.cs, ITrainingRewardRepository.cs, Perpetuum.Zones.Training.Reward, GetAllRewards(), ITrainingRewardRepository

### Community 1842 - "Entity (Community 1842)"
Cohesion: 0.70
Nodes (5): ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule.cs, ZoneRequestHandlersModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1843 - "Entity (Community 1843)"
Cohesion: 0.70
Nodes (5): MissionsModule.cs, MissionsModule.cs, Perpetuum.Bootstrapper.Modules, Load(), MissionsModule

### Community 1841 - "Entity (Community 1841)"
Cohesion: 0.70
Nodes (5): ChangeSessionPassword.cs, ChangeSessionPassword.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ChangeSessionPassword()

### Community 1840 - "Entity (Community 1840)"
Cohesion: 0.70
Nodes (5): GetAccountsWithCharacters.cs, GetAccountsWithCharacters.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), GetAccountsWithCharacters()

### Community 1802 - "Entity (Community 1802)"
Cohesion: 0.70
Nodes (5): CorporationAlias.cs, CorporationAlias.cs, ToDictionary(), CorporationAlias(), Perpetuum.Groups.Corporations

### Community 1800 - "Entity (Community 1800)"
Cohesion: 0.70
Nodes (5): IRobotTemplateRepository.cs, IRobotTemplateRepository.cs, DeleteByID(), Perpetuum.Items.Templates, IRobotTemplateRepository

### Community 1801 - "Entity (Community 1801)"
Cohesion: 0.70
Nodes (5): IFinder.cs, IFinder.cs, Find(), Perpetuum, IFinder

### Community 1799 - "Entity (Community 1799)"
Cohesion: 0.40
Nodes (5): ItemTemplate.cs, ItemTemplate(), OnValidate(), OnBuild(), if()

### Community 1967 - "Entity (Community 1967)"
Cohesion: 0.70
Nodes (5): LockingTimeProperty.cs, LockingTimeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, CalculateValue(), LockingTimeProperty()

### Community 1965 - "Entity (Community 1965)"
Cohesion: 0.70
Nodes (5): ProximityProbeDeployer.cs, ProximityProbeDeployer.cs, ProximityProbeDeployer(), Perpetuum.Zones.ProximityProbes, CreateDeployableItem()

### Community 1966 - "Entity (Community 1966)"
Cohesion: 0.70
Nodes (5): MaxTargetingRangeProperty.cs, MaxTargetingRangeProperty.cs, Perpetuum.Zones.Locking.UnitProperties, MaxTargetingRangeProperty(), CalculateValue()

### Community 1963 - "Entity (Community 1963)"
Cohesion: 0.70
Nodes (5): SaveMineralNode.cs, SaveMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, SaveMineralNode(), Execute()

### Community 1964 - "Entity (Community 1964)"
Cohesion: 0.70
Nodes (5): PunchBag.cs, PunchBag.cs, Perpetuum.Zones.PunchBags, PunchBag, ToDictionary()

### Community 1855 - "Entity (Community 1855)"
Cohesion: 0.70
Nodes (5): ItemResearchLevel.cs, ItemResearchLevel.cs, ToDictionary(), Perpetuum.Services.ProductionEngine, ItemResearchLevel

### Community 1852 - "Entity (Community 1852)"
Cohesion: 0.70
Nodes (5): FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer.cs, FieldReactorStabilizerEffectGeneratorDeployer(), CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators

### Community 1853 - "Entity (Community 1853)"
Cohesion: 0.70
Nodes (5): ProductionRefreshInfo.cs, ProductionRefreshInfo.cs, ToString(), ProductionRefreshInfo, Perpetuum.Services.ProductionEngine

### Community 1854 - "Entity (Community 1854)"
Cohesion: 0.70
Nodes (5): NextRoundProduction.cs, NextRoundProduction.cs, Perpetuum.Services.ProductionEngine, NextRoundProduction(), DoNextRound()

### Community 1851 - "Entity (Community 1851)"
Cohesion: 0.70
Nodes (5): EffectInfo.cs, EffectInfo.cs, Perpetuum.Zones.Effects, EffectInfo(), ToDictionary()

### Community 1904 - "Entity (Community 1904)"
Cohesion: 0.70
Nodes (5): TechTreeGroupInfo.cs, TechTreeGroupInfo.cs, TechTreeGroupInfo, Perpetuum.Services.TechTree, ToDictionary()

### Community 1906 - "Entity (Community 1906)"
Cohesion: 0.70
Nodes (5): SparkExtension.cs, SparkExtension.cs, ToDictionary(), Perpetuum.Services.Sparks, SparkExtension

### Community 1905 - "Entity (Community 1905)"
Cohesion: 0.70
Nodes (5): Points.cs, Points.cs, Perpetuum.Services.TechTree, Points(), ToDictionary()

### Community 1907 - "Entity (Community 1907)"
Cohesion: 0.70
Nodes (5): ISparkExtensionsReader.cs, ISparkExtensionsReader.cs, GetAllBySparkID(), Perpetuum.Services.Sparks, ISparkExtensionsReader

### Community 1903 - "Entity (Community 1903)"
Cohesion: 0.40
Nodes (5): Trade.cs, Trade(), TransferCredit(), foreach(), if()

### Community 1825 - "Entity (Community 1825)"
Cohesion: 0.70
Nodes (5): CharacterRemoveFromCache.cs, CharacterRemoveFromCache.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterRemoveFromCache

### Community 1823 - "Entity (Community 1823)"
Cohesion: 0.70
Nodes (5): CharacterSetCredit.cs, CharacterSetCredit.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetCredit

### Community 1822 - "Entity (Community 1822)"
Cohesion: 0.40
Nodes (5): ZoneEnvironmentHandler.cs, CollectEnvironmentFromPosition(), for(), if(), ZoneEnvironmentHandler()

### Community 1824 - "Entity (Community 1824)"
Cohesion: 0.70
Nodes (5): CharacterSetBlockTrades.cs, CharacterSetBlockTrades.cs, Perpetuum.RequestHandlers.Characters, CharacterSetBlockTrades, HandleRequest()

### Community 1821 - "Entity (Community 1821)"
Cohesion: 0.40
Nodes (5): EntityEnvironment.cs, Perpetuum.Zones.Environments, LoadEnvironmentSql(), ConvertTilesToList(), EntityEnvironmentDescription()

### Community 1873 - "Entity (Community 1873)"
Cohesion: 0.70
Nodes (5): IArtifactLootGenerator.cs, IArtifactLootGenerator.cs, IArtifactLootGenerator, Perpetuum.Zones.Artifacts.Generators.Loot, GenerateLoot()

### Community 1874 - "Entity (Community 1874)"
Cohesion: 0.70
Nodes (5): IArtifactGenerator.cs, IArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, IArtifactGenerator, GenerateArtifacts()

### Community 1871 - "Entity (Community 1871)"
Cohesion: 0.70
Nodes (5): ICombatLogSaver.cs, ICombatLogSaver.cs, Perpetuum.Zones.CombatLogs, Save(), ICombatLogSaver

### Community 1872 - "Entity (Community 1872)"
Cohesion: 0.70
Nodes (5): MissionArtifactReader.cs, MissionArtifactReader.cs, GetArtifacts(), Perpetuum.Zones.Artifacts.Repositories, MissionArtifactReader()

### Community 1773 - "Entity (Community 1773)"
Cohesion: 0.70
Nodes (5): GangExtensions.cs, GangExtensions.cs, IsMember(), if(), Perpetuum.Groups.Gangs

### Community 1770 - "Entity (Community 1770)"
Cohesion: 0.70
Nodes (5): EPBoost.cs, EPBoost.cs, Perpetuum.Items, Activate(), EPBoost

### Community 1771 - "Entity (Community 1771)"
Cohesion: 0.70
Nodes (5): IMessage.cs, IMessage.cs, IMessage, ToBytes(), Perpetuum

### Community 1772 - "Entity (Community 1772)"
Cohesion: 0.40
Nodes (5): HostOnlineStateWriter.cs, Update(), Stop(), if(), Perpetuum.Host

### Community 1577 - "Entity (Community 1577)"
Cohesion: 0.40
Nodes (5): LimitiedCapacityContainer.cs, if(), ToDictionary(), IsEnoughCapacity(), GetCapacityInfo()

### Community 1578 - "Entity (Community 1578)"
Cohesion: 0.70
Nodes (5): SeasonModule.cs, SeasonModule.cs, Perpetuum.Bootstrapper.Modules, SeasonModule, Load()

### Community 1576 - "Entity (Community 1576)"
Cohesion: 0.70
Nodes (5): YellowPagesDelete.cs, YellowPagesDelete.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages, YellowPagesDelete()

### Community 1579 - "Entity (Community 1579)"
Cohesion: 0.70
Nodes (5): IntrusionSetPauseTime.cs, IntrusionSetPauseTime.cs, HandleRequest(), Perpetuum.RequestHandlers.Intrusion, IntrusionSetPauseTime

### Community 1763 - "Entity (Community 1763)"
Cohesion: 0.40
Nodes (5): SensorJammerModule.cs, Perpetuum.Modules, AddProperty(), OnAction(), AcceptVisitor()

### Community 1761 - "Entity (Community 1761)"
Cohesion: 0.70
Nodes (5): MineralScanResultList.cs, MineralScanResultList.cs, HandleRequest(), Perpetuum.RequestHandlers, MineralScanResultList

### Community 1760 - "Entity (Community 1760)"
Cohesion: 0.40
Nodes (5): MarketRemoveItems.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 1762 - "Entity (Community 1762)"
Cohesion: 0.70
Nodes (5): NewsCategory.cs, NewsCategory.cs, HandleRequest(), Perpetuum.RequestHandlers, NewsCategory()

### Community 1624 - "Entity (Community 1624)"
Cohesion: 0.40
Nodes (5): NewItemDialogViewModel.cs, TryAdd(), if(), OnPropertyChanged(), catch()

### Community 1622 - "Entity (Community 1622)"
Cohesion: 0.70
Nodes (5): TeleportToZoneObject.cs, TeleportToZoneObject.cs, TeleportToZoneObject, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1623 - "Entity (Community 1623)"
Cohesion: 0.40
Nodes (5): EconomyNicFlowViewModel.cs, OnIsLoadingChanged(), foreach(), TotalOut(), OnPropertyChanged()

### Community 1621 - "Entity (Community 1621)"
Cohesion: 0.40
Nodes (5): EconomyMoneySupplyViewModel.cs, Perpetuum.AdminTool.ViewModels, RefreshAsync(), CanRefresh(), EconomyMoneySupplyViewModel()

### Community 1817 - "Entity (Community 1817)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockNew.cs, ZoneNpcFlockNew.cs, Perpetuum.RequestHandlers.Zone, ZoneNpcFlockNew(), HandleRequest()

### Community 1815 - "Entity (Community 1815)"
Cohesion: 0.70
Nodes (5): ZoneDebugLOS.cs, ZoneDebugLOS.cs, ZoneDebugLOS, Perpetuum.RequestHandlers, HandleRequest()

### Community 1816 - "Entity (Community 1816)"
Cohesion: 0.70
Nodes (5): ZoneSetQueueLength.cs, ZoneSetQueueLength.cs, ZoneSetQueueLength, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1814 - "Entity (Community 1814)"
Cohesion: 0.70
Nodes (5): ZoneRemoveObject.cs, ZoneRemoveObject.cs, HandleRequest(), Perpetuum.RequestHandlers, ZoneRemoveObject()

### Community 1813 - "Entity (Community 1813)"
Cohesion: 0.40
Nodes (5): ZoneSaveLayer.cs, Perpetuum.RequestHandlers, HandleRequest(), foreach(), if()

### Community 1591 - "Entity (Community 1591)"
Cohesion: 0.70
Nodes (5): GetMyHighScores.cs, GetMyHighScores.cs, HandleRequest(), GetMyHighScores(), Perpetuum.RequestHandlers

### Community 1593 - "Entity (Community 1593)"
Cohesion: 0.70
Nodes (5): ICharacterProfileRepository.cs, ICharacterProfileRepository.cs, Perpetuum.Accounting.Characters, GetAllByAccount(), ICharacterProfileRepository

### Community 1592 - "Entity (Community 1592)"
Cohesion: 0.70
Nodes (5): SocialGetMyList.cs, SocialGetMyList.cs, Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialGetMyList

### Community 1959 - "Entity (Community 1959)"
Cohesion: 0.40
Nodes (5): EncryptedTcpConnection.cs, for(), OnProcessOutputPacketData(), OnProcessReceivedRawData(), Perpetuum.Network

### Community 1955 - "Entity (Community 1955)"
Cohesion: 0.70
Nodes (5): IUsableItem.cs, IUsableItem.cs, UseItem(), IUsableItem, Perpetuum.Zones

### Community 1956 - "Entity (Community 1956)"
Cohesion: 0.40
Nodes (5): Observer.cs, Create(), OnCompleted(), OnDispose(), OnNext()

### Community 1957 - "Entity (Community 1957)"
Cohesion: 0.70
Nodes (5): QueueExtensions.cs, QueueExtensions.cs, foreach(), if(), Perpetuum

### Community 1958 - "Entity (Community 1958)"
Cohesion: 0.70
Nodes (5): Http.cs, Http.cs, Post(), Perpetuum.Network, using()

### Community 1954 - "Entity (Community 1954)"
Cohesion: 0.40
Nodes (5): EquipmentSetRepository.cs, Perpetuum.Robots.EquipmentSets, Init(), GetThresholds(), GetSetIdsForDefinition()

### Community 1618 - "Entity (Community 1618)"
Cohesion: 0.70
Nodes (5): StandingLogEntry.cs, StandingLogEntry.cs, StandingLogEntry, ToDictionary(), Perpetuum.Services.Standing

### Community 1617 - "Entity (Community 1617)"
Cohesion: 0.40
Nodes (5): TradeItem.cs, ItemTradeInfoBuilder, Perpetuum.Services.Trading, GetTradeInfo(), ToDictionary()

### Community 1616 - "Entity (Community 1616)"
Cohesion: 0.40
Nodes (5): PackageRepository.cs, Perpetuum.AdminTool.Packages, LoadAllPackagesAsync(), LoadSeasonUsageAsync(), LoadPackageItemsAsync()

### Community 1615 - "Entity (Community 1615)"
Cohesion: 0.40
Nodes (5): WeatherInfo.cs, Update(), getWeatherState(), Perpetuum.Services.Weather, CreateUpdatePacket()

### Community 1719 - "Entity (Community 1719)"
Cohesion: 0.70
Nodes (5): ChannelGetMutedCharacters.cs, ChannelGetMutedCharacters.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelGetMutedCharacters

### Community 1718 - "Entity (Community 1718)"
Cohesion: 0.70
Nodes (5): PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture.cs, PerpetuumStaticsFixture(), Dispose(), Perpetuum.Tests.Infrastructure

### Community 1720 - "Entity (Community 1720)"
Cohesion: 0.70
Nodes (5): ChannelGetBannedMembers.cs, ChannelGetBannedMembers.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelGetBannedMembers()

### Community 1721 - "Entity (Community 1721)"
Cohesion: 0.40
Nodes (5): Issue039InsuranceTransactionTests.cs, Perpetuum.Tests.Regression, Both_statements_run_and_in_order(), The_cache_reload_runs_outside_any_transaction(), The_recalculation_runs_inside_a_transaction()

### Community 1960 - "Entity (Community 1960)"
Cohesion: 0.70
Nodes (5): ZoneSessionExtensions.cs, ZoneSessionExtensions.cs, foreach(), Perpetuum.Zones, SendPackets()

### Community 1962 - "Entity (Community 1962)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Player.cs, TryGetPlayer(), GetPrimaryLockedTileOrThrow(), GetPlayerByCharacterId(), if()

### Community 1961 - "Entity (Community 1961)"
Cohesion: 0.40
Nodes (5): ZoneManager.cs, GetZone(), ContainsZone(), foreach(), if()

### Community 2066 - "Entity (Community 2066)"
Cohesion: 0.70
Nodes (5): ChannelMyList.cs, ChannelMyList.cs, Perpetuum.RequestHandlers.Channels, ChannelMyList(), HandleRequest()

### Community 2065 - "Entity (Community 2065)"
Cohesion: 0.70
Nodes (5): MarketTaxLogList.cs, MarketTaxLogList.cs, MarketTaxLogList, Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2062 - "Entity (Community 2062)"
Cohesion: 0.70
Nodes (5): ProductionSetInsurance.cs, ProductionSetInsurance.cs, Perpetuum.RequestHandlers.Production, ProductionSetInsurance, HandleRequest()

### Community 2063 - "Entity (Community 2063)"
Cohesion: 0.70
Nodes (5): DefaultItemPropertyModifiers.cs, DefaultItemPropertyModifiers.cs, GetPropertyModifiers(), Perpetuum.Items, DefaultItemPropertyModifiers()

### Community 2061 - "Entity (Community 2061)"
Cohesion: 0.70
Nodes (5): ChannelSetMemberRole.cs, ChannelSetMemberRole.cs, ChannelSetMemberRole(), HandleRequest(), Perpetuum.RequestHandlers.Channels

### Community 2064 - "Entity (Community 2064)"
Cohesion: 0.40
Nodes (5): ModulePropertyModifiersReader.cs, Init(), Perpetuum.Modules, GetModifiers(), if()

### Community 1745 - "Entity (Community 1745)"
Cohesion: 0.70
Nodes (5): ExtensionGetPointParameters.cs, ExtensionGetPointParameters.cs, ExtensionGetPointParameters(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1742 - "Entity (Community 1742)"
Cohesion: 0.70
Nodes (5): BaseGetOwnershipInfo.cs, BaseGetOwnershipInfo.cs, HandleRequest(), BaseGetOwnershipInfo, Perpetuum.RequestHandlers.Intrusion

### Community 1743 - "Entity (Community 1743)"
Cohesion: 0.70
Nodes (5): GetHighScores.cs, GetHighScores.cs, GetHighScores(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1744 - "Entity (Community 1744)"
Cohesion: 0.40
Nodes (5): GangInviteReply.cs, using(), PerpetuumException(), Perpetuum.RequestHandlers.Gangs, HandleRequest()

### Community 1868 - "Entity (Community 1868)"
Cohesion: 0.70
Nodes (5): PBSEventArgs.cs, PBSEventArgs.cs, NodeAttackedEventArgs(), PBSEventArgs(), Perpetuum.Zones.PBS

### Community 1869 - "Entity (Community 1869)"
Cohesion: 0.70
Nodes (5): IZoneEffectRepository.cs, IZoneEffectRepository.cs, IZoneEffectRepository, GetZoneEffects(), Perpetuum.Zones.Effects.ZoneEffects

### Community 1870 - "Entity (Community 1870)"
Cohesion: 0.40
Nodes (5): Effect.cs, Effect(), if(), foreach(), OnRemoved()

### Community 1867 - "Entity (Community 1867)"
Cohesion: 0.70
Nodes (5): MaterialTypeExtensions.cs, MaterialTypeExtensions.cs, Perpetuum.Zones.Terrains.Materials, GetName(), ToMaterialType()

### Community 1991 - "Entity (Community 1991)"
Cohesion: 0.70
Nodes (5): MarketCreateGammaPlasmaOrders.cs, MarketCreateGammaPlasmaOrders.cs, HandleRequest(), MarketCreateGammaPlasmaOrders(), Perpetuum.RequestHandlers.Markets

### Community 1992 - "Entity (Community 1992)"
Cohesion: 0.70
Nodes (5): CharacterSetHomeBase.cs, CharacterSetHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetHomeBase

### Community 1994 - "Entity (Community 1994)"
Cohesion: 0.70
Nodes (5): ExtensionGetAll.cs, ExtensionGetAll.cs, Perpetuum.RequestHandlers.Extensions, HandleRequest(), ExtensionGetAll()

### Community 1993 - "Entity (Community 1993)"
Cohesion: 0.70
Nodes (5): ISapAttackersRepository.cs, ISapAttackersRepository.cs, ISapAttackersRepository, CreateSapAttackersSpawn(), Perpetuum.Zones.NpcSystem.SapAttackers

### Community 1886 - "Entity (Community 1886)"
Cohesion: 0.40
Nodes (5): StationaryIdleAI.cs, ToHomeAI(), Perpetuum.Zones.NpcSystem.AI, Enter(), Update()

### Community 1883 - "Entity (Community 1883)"
Cohesion: 0.40
Nodes (5): PBSEgg.cs, SetStartCore(), PBSEgg(), if(), DoSummon()

### Community 1884 - "Entity (Community 1884)"
Cohesion: 0.70
Nodes (5): PBSDeployer.cs, PBSDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.PBS, PBSDeployer()

### Community 1885 - "Entity (Community 1885)"
Cohesion: 0.70
Nodes (5): IPBSEventHandler.cs, IPBSEventHandler.cs, Perpetuum.Zones.PBS, HandlePBSEvent(), IPBSEventHandler

### Community 1662 - "Entity (Community 1662)"
Cohesion: 0.70
Nodes (5): ZoneCleanObstacleBlocking.cs, ZoneCleanObstacleBlocking.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCleanObstacleBlocking

### Community 1863 - "Entity (Community 1863)"
Cohesion: 0.70
Nodes (5): SiegeHackModule.cs, SiegeHackModule.cs, Perpetuum.Modules, OnAction(), SiegeHackModule()

### Community 1660 - "Entity (Community 1660)"
Cohesion: 0.70
Nodes (5): IZoneUnitReader.cs, IZoneUnitReader.cs, Perpetuum.Zones.ZoneEntityRepositories, GetAll(), IZoneUnitReader

### Community 1866 - "Entity (Community 1866)"
Cohesion: 0.40
Nodes (5): MineralExtractor.cs, for(), MineralDistance(), if(), MineralExtractor()

### Community 1865 - "Entity (Community 1865)"
Cohesion: 0.70
Nodes (5): ILoginQueueService.cs, ILoginQueueService.cs, ILoginQueueService, Perpetuum.Services.Relay, EnqueueAccount()

### Community 1661 - "Entity (Community 1661)"
Cohesion: 0.70
Nodes (5): ZoneCancelEnterQueue.cs, ZoneCancelEnterQueue.cs, Perpetuum.RequestHandlers.Zone, ZoneCancelEnterQueue, HandleRequest()

### Community 1864 - "Entity (Community 1864)"
Cohesion: 0.40
Nodes (5): TerraformableAltitude.cs, if(), Perpetuum.Zones.Terrains, OnUpdating(), for()

### Community 1672 - "Entity (Community 1672)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEventFormatter.cs, EpForActivityLogEventFormatter.cs, Perpetuum.Accounting, EpForActivityLogger, BuildCommand()

### Community 1669 - "Entity (Community 1669)"
Cohesion: 0.70
Nodes (5): TransactionLogEventBuilderExtensions.cs, TransactionLogEventBuilderExtensions.cs, SetInvolvedCharacter(), SetCharacter(), Perpetuum.Accounting.Characters

### Community 1671 - "Entity (Community 1671)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantsMode.cs, ZoneSetPlantsMode.cs, ZoneSetPlantsMode, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1670 - "Entity (Community 1670)"
Cohesion: 0.70
Nodes (5): EpForActivityLogEvent.cs, EpForActivityLogEvent.cs, Perpetuum.Accounting, ToDictionary(), EpForActivityLogEvent()

### Community 1640 - "Entity (Community 1640)"
Cohesion: 0.70
Nodes (5): PBSMiningTower.cs, PBSMiningTower.cs, Perpetuum.Zones.PBS.EffectNodes, FeedWithItems(), PBSMiningTower

### Community 1637 - "Entity (Community 1637)"
Cohesion: 0.70
Nodes (5): ProductionLineList.cs, ProductionLineList.cs, ProductionLineList(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1639 - "Entity (Community 1639)"
Cohesion: 0.70
Nodes (5): FlockConfiguration.cs, FlockConfiguration.cs, Perpetuum.Zones.NpcSystem.Flocks, FlockConfiguration(), ToString()

### Community 1638 - "Entity (Community 1638)"
Cohesion: 0.70
Nodes (5): ProductionMergeResearchKitsMultiQuery.cs, ProductionMergeResearchKitsMultiQuery.cs, Perpetuum.RequestHandlers.Production, ProductionMergeResearchKitsMultiQuery(), HandleRequest()

### Community 1888 - "Entity (Community 1888)"
Cohesion: 0.70
Nodes (5): SentryTurretCombatAI.cs, SentryTurretCombatAI.cs, Perpetuum.Zones.NpcSystem.AI, InitSelector(), SentryTurretCombatAI()

### Community 1889 - "Entity (Community 1889)"
Cohesion: 0.40
Nodes (5): FleeAI.cs, StartRetreatPath(), if(), foreach(), FleeAI()

### Community 1887 - "Entity (Community 1887)"
Cohesion: 0.40
Nodes (5): StationaryCombatAI.cs, SetPrimaryDwellTime(), Perpetuum.Zones.NpcSystem.AI, Update(), InitSelector()

### Community 1890 - "Entity (Community 1890)"
Cohesion: 0.40
Nodes (5): SpecimenProcessingSAP.cs, SiegeItem(), if(), SendProgressToPlayer(), SpecimenProcessingSAP()

### Community 1968 - "Entity (Community 1968)"
Cohesion: 0.70
Nodes (5): TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder.cs, TerrainLockParametersPacketBuilder(), Build(), Perpetuum.Zones.Locking.Locks

### Community 1970 - "Entity (Community 1970)"
Cohesion: 0.70
Nodes (5): DisplaySpots.cs, DisplaySpots.cs, Perpetuum.RequestHandlers.Zone.StatsMapDrawing, DrawResultOnBitmap(), DisplaySpots()

### Community 1971 - "Entity (Community 1971)"
Cohesion: 0.70
Nodes (5): TechTreeInfo.cs, TechTreeInfo.cs, Perpetuum.RequestHandlers.TechTree, TechTreeInfo(), HandleRequest()

### Community 1969 - "Entity (Community 1969)"
Cohesion: 0.70
Nodes (5): AnonymousObservable.cs, AnonymousObservable.cs, Perpetuum.Reactive, _onSubscribe(), AnonymousObservable()

### Community 1692 - "Entity (Community 1692)"
Cohesion: 0.70
Nodes (5): ZoneGetPlantsMode.cs, ZoneGetPlantsMode.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneGetPlantsMode

### Community 1693 - "Entity (Community 1693)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRent.cs, CorporationDocumentRent.cs, HandleRequest(), CorporationDocumentRent, Perpetuum.RequestHandlers.Corporations

### Community 1691 - "Entity (Community 1691)"
Cohesion: 0.70
Nodes (5): Cell.cs, Cell.cs, Cell(), ToString(), Perpetuum.Collections.Spatial

### Community 1804 - "Entity (Community 1804)"
Cohesion: 0.40
Nodes (5): EnumerableExtensions.cs, foreach(), if(), GetEnumerator(), NotOfTypeHolder()

### Community 1803 - "Entity (Community 1803)"
Cohesion: 0.70
Nodes (5): GenericTypeExtensions.cs, GenericTypeExtensions.cs, return(), Perpetuum, if()

### Community 1805 - "Entity (Community 1805)"
Cohesion: 0.70
Nodes (5): SelfDestructCountdownEffect.cs, SelfDestructCountdownEffect.cs, OnRemoved(), Perpetuum.Zones.Effects, SelfDestructCountdownEffect

### Community 1806 - "Entity (Community 1806)"
Cohesion: 0.70
Nodes (5): IEntityVisitor.cs, IEntityVisitor.cs, Visit(), Perpetuum.EntityFramework, IEntityVisitor

### Community 2001 - "Entity (Community 2001)"
Cohesion: 0.70
Nodes (5): SignIn.cs, SignIn.cs, LoadAccount(), SignIn(), Perpetuum.RequestHandlers

### Community 2003 - "Entity (Community 2003)"
Cohesion: 0.40
Nodes (5): SignInRequestHandler.cs, SignInRequestHandler(), Perpetuum.RequestHandlers, HandleRequest(), LoadAccount()

### Community 2004 - "Entity (Community 2004)"
Cohesion: 0.40
Nodes (5): ArmorRepairModule.cs, if(), switch(), OnAction(), OnRepair()

### Community 2000 - "Entity (Community 2000)"
Cohesion: 0.40
Nodes (5): ExtensionGive.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Extensions, Extension()

### Community 2002 - "Entity (Community 2002)"
Cohesion: 0.40
Nodes (5): GeoScannerAmmo.cs, AddProperty(), GeoScannerAmmo(), Perpetuum.Zones.Scanning.Ammos, CalculateValue()

### Community 1999 - "Entity (Community 1999)"
Cohesion: 0.70
Nodes (5): ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints.cs, ExtensionGetAvailablePoints(), Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1795 - "Entity (Community 1795)"
Cohesion: 0.70
Nodes (5): UnitUpdatePacketBuilder.cs, UnitUpdatePacketBuilder.cs, Perpetuum.Units, Build(), UnitUpdatePacketBuilder()

### Community 1794 - "Entity (Community 1794)"
Cohesion: 0.70
Nodes (5): NullArtifactGenerator.cs, NullArtifactGenerator.cs, Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), NullArtifactGenerator

### Community 1792 - "Entity (Community 1792)"
Cohesion: 0.70
Nodes (5): CharacterSetMoodMessage.cs, CharacterSetMoodMessage.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterSetMoodMessage

### Community 1793 - "Entity (Community 1793)"
Cohesion: 0.70
Nodes (5): BlobEmitterUnit.cs, BlobEmitterUnit.cs, Perpetuum.Zones.Blobs.BlobEmitters, OnUpdate(), BlobEmitterUnit

### Community 1609 - "Entity (Community 1609)"
Cohesion: 0.70
Nodes (5): TradeRequestHandler.cs, TradeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.Trades, CheckTradersAndThrowIfFailed()

### Community 1606 - "Entity (Community 1606)"
Cohesion: 0.40
Nodes (5): IState.cs, Update(), Exit(), AnonymousState(), Enter()

### Community 1608 - "Entity (Community 1608)"
Cohesion: 0.70
Nodes (5): CloneExtendedData.cs, CloneExtendedData.cs, CloneExtendedData, public(), Perpetuum.AdminTool.NewItem

### Community 1607 - "Entity (Community 1607)"
Cohesion: 0.70
Nodes (5): MissionGetSupply.cs, MissionGetSupply.cs, HandleRequest(), MissionGetSupply, Perpetuum.RequestHandlers.Zone.MissionRequests

### Community 1679 - "Entity (Community 1679)"
Cohesion: 0.40
Nodes (5): LazyDictionary.cs, LazyDictionary(), Add(), GetEnumerator(), Remove()

### Community 1681 - "Entity (Community 1681)"
Cohesion: 0.70
Nodes (5): ZoneEntityChangeState.cs, ZoneEntityChangeState.cs, Perpetuum.RequestHandlers.Zone, ZoneEntityChangeState, HandleRequest()

### Community 1680 - "Entity (Community 1680)"
Cohesion: 0.70
Nodes (5): ZoneGetQueueInfo.cs, ZoneGetQueueInfo.cs, HandleRequest(), ZoneGetQueueInfo, Perpetuum.RequestHandlers.Zone

### Community 1952 - "Entity (Community 1952)"
Cohesion: 0.40
Nodes (5): FittingPresetRepositoryBase.cs, Get(), CreateRobotFittingPresetFromRecord(), GetAll(), DeleteById()

### Community 1953 - "Entity (Community 1953)"
Cohesion: 0.70
Nodes (5): IEquipmentSetBonusCalculator.cs, IEquipmentSetBonusCalculator.cs, Compute(), IEquipmentSetBonusCalculator, Perpetuum.Robots.EquipmentSets

### Community 1950 - "Entity (Community 1950)"
Cohesion: 0.40
Nodes (5): Robot.Helpers.cs, Perpetuum.Robots, Robot, GetOrThrow(), Build()

### Community 1951 - "Entity (Community 1951)"
Cohesion: 0.70
Nodes (5): IFittingPresetRepository.cs, IFittingPresetRepository.cs, Perpetuum.Robots.Fitting, DeleteById(), IFittingPresetRepository

### Community 1938 - "Entity (Community 1938)"
Cohesion: 0.40
Nodes (5): Behavior.cs, RemoteControlledDroneBehavior(), PassiveBehavior(), NeutralBehavior(), Behavior()

### Community 1939 - "Entity (Community 1939)"
Cohesion: 0.40
Nodes (5): Turret.cs, Turret(), IsHostile(), if(), LockHostile()

### Community 1941 - "Entity (Community 1941)"
Cohesion: 0.40
Nodes (5): HarvestLogHandler.cs, HarvestLogHandler(), foreach(), if(), WriteHarvestLogToSql()

### Community 1940 - "Entity (Community 1940)"
Cohesion: 0.40
Nodes (5): TechTreePointsHandler.cs, Perpetuum.Services.TechTree, AddAvailablePointsToDictionary(), GetAvailablePoints(), UpdatePoints()

### Community 1937 - "Entity (Community 1937)"
Cohesion: 0.70
Nodes (5): IFlockConfigurationRepository.cs, IFlockConfigurationRepository.cs, Perpetuum.Zones.NpcSystem.Flocks, IFlockConfigurationRepository, GetAllByPresence()

### Community 1634 - "Entity (Community 1634)"
Cohesion: 0.70
Nodes (5): PbsModule.cs, PbsModule.cs, Load(), PbsModule, Perpetuum.Bootstrapper.Modules

### Community 1636 - "Entity (Community 1636)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceQuery.cs, ProductionInsuranceQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionInsuranceQuery()

### Community 1635 - "Entity (Community 1635)"
Cohesion: 0.40
Nodes (5): Creature.cs, SelectOptimalLockIndustrialTargetFor(), UpdateVisibility(), if(), OnUnitTileChanged()

### Community 1704 - "Entity (Community 1704)"
Cohesion: 0.70
Nodes (5): ZoneDecorAdd.cs, ZoneDecorAdd.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneDecorAdd()

### Community 1701 - "Entity (Community 1701)"
Cohesion: 0.40
Nodes (5): ContainerAccessChecker.cs, Visit(), if(), ContainerAccessChecker(), CheckAccess()

### Community 1703 - "Entity (Community 1703)"
Cohesion: 0.70
Nodes (5): ZoneCreateIsland.cs, ZoneCreateIsland.cs, HandleRequest(), ZoneCreateIsland, Perpetuum.RequestHandlers.Zone

### Community 1702 - "Entity (Community 1702)"
Cohesion: 0.70
Nodes (5): ZoneCreateGarder.cs, ZoneCreateGarder.cs, Perpetuum.RequestHandlers.Zone, ZoneCreateGarder, HandleRequest()

### Community 1612 - "Entity (Community 1612)"
Cohesion: 0.40
Nodes (5): NewItemRepository.cs, while(), using(), NewItemRepository(), if()

### Community 1614 - "Entity (Community 1614)"
Cohesion: 0.40
Nodes (5): NewRobotRepository.cs, LoadChassisBonusesAsync(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData(), if()

### Community 1613 - "Entity (Community 1613)"
Cohesion: 0.70
Nodes (5): DeletePortMappingRequestMessage.cs, DeletePortMappingRequestMessage.cs, ToXml(), Open.Nat.Upnp.Messages.Requests, DeletePortMappingRequestMessage()

### Community 2058 - "Entity (Community 2058)"
Cohesion: 0.40
Nodes (5): TeleportConnectColumns.cs, using(), if(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2057 - "Entity (Community 2057)"
Cohesion: 0.70
Nodes (5): ChannelKick.cs, ChannelKick.cs, HandleRequest(), ChannelKick(), Perpetuum.RequestHandlers.Channels

### Community 2059 - "Entity (Community 2059)"
Cohesion: 0.40
Nodes (5): ObjectCacheExtensions.cs, Set(), return(), if(), SetWithAbsoluteExpiration()

### Community 2060 - "Entity (Community 2060)"
Cohesion: 0.70
Nodes (5): DetectionStrengthProperty.cs, DetectionStrengthProperty.cs, Perpetuum.Units.UnitProperties, CalculateValue(), DetectionStrengthProperty()

### Community 2056 - "Entity (Community 2056)"
Cohesion: 0.70
Nodes (5): MarketGetAveragePrices.cs, MarketGetAveragePrices.cs, Perpetuum.RequestHandlers.Markets, MarketGetAveragePrices, HandleRequest()

### Community 1908 - "Entity (Community 1908)"
Cohesion: 0.70
Nodes (5): ISocialService.cs, ISocialService.cs, Perpetuum.Services.Social, ISocialService, GetCharacterSocial()

### Community 1909 - "Entity (Community 1909)"
Cohesion: 0.70
Nodes (5): IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory.cs, IMineralNodeGeneratorFactory, Perpetuum.Zones.Terrains.Materials.Minerals.Generators, Create()

### Community 1911 - "Entity (Community 1911)"
Cohesion: 0.40
Nodes (5): SizeExtensions.cs, Contains(), Diagonal(), Position(), ToArea()

### Community 1910 - "Entity (Community 1910)"
Cohesion: 0.70
Nodes (5): ZoneMoveUnit.cs, ZoneMoveUnit.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, ZoneMoveUnit()

### Community 1541 - "Entity (Community 1541)"
Cohesion: 0.70
Nodes (5): MarketListFacilities.cs, MarketListFacilities.cs, Perpetuum.RequestHandlers.Markets, MarketListFacilities(), HandleRequest()

### Community 1542 - "Entity (Community 1542)"
Cohesion: 0.70
Nodes (5): CorporationGetReputation.cs, CorporationGetReputation.cs, HandleRequest(), CorporationGetReputation(), Perpetuum.RequestHandlers.Corporations

### Community 1543 - "Entity (Community 1543)"
Cohesion: 0.70
Nodes (5): ChangeApplier.cs, ChangeApplier.cs, Perpetuum.AdminTool.Editing, ChangeApplier(), ExecuteAsync()

### Community 1791 - "Entity (Community 1791)"
Cohesion: 0.70
Nodes (5): CharacterTransactionHistory.cs, CharacterTransactionHistory.cs, HandleRequest(), CharacterTransactionHistory, Perpetuum.RequestHandlers.Characters

### Community 1789 - "Entity (Community 1789)"
Cohesion: 0.70
Nodes (5): AllianceDescription.cs, AllianceDescription.cs, ToDictionary(), Perpetuum.Groups.Alliances, AllianceDescription

### Community 1788 - "Entity (Community 1788)"
Cohesion: 0.70
Nodes (5): ProductionComponentsList.cs, ProductionComponentsList.cs, ProductionComponentsList(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1790 - "Entity (Community 1790)"
Cohesion: 0.40
Nodes (5): Chat.cs, if(), Perpetuum.RequestHandlers, HandleRequest(), catch()

### Community 1567 - "Entity (Community 1567)"
Cohesion: 0.70
Nodes (5): DataRecordStepper.cs, DataRecordStepper.cs, IDataRecordStepper, Perpetuum.Data, DataRecordStepper()

### Community 1565 - "Entity (Community 1565)"
Cohesion: 0.70
Nodes (5): GetEffects.cs, GetEffects.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEffects()

### Community 1564 - "Entity (Community 1564)"
Cohesion: 0.70
Nodes (5): Database.cs, Database.cs, if(), Perpetuum.Data, foreach()

### Community 1566 - "Entity (Community 1566)"
Cohesion: 0.70
Nodes (5): ProductionServerInfo.cs, ProductionServerInfo.cs, ProductionServerInfo(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1688 - "Entity (Community 1688)"
Cohesion: 0.70
Nodes (5): ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList.cs, ZoneEnvironmentDescriptionList, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1685 - "Entity (Community 1685)"
Cohesion: 0.40
Nodes (5): WeightedCollection.cs, Perpetuum.Collections, WeightedCollection, Add(), GetRandom()

### Community 1687 - "Entity (Community 1687)"
Cohesion: 0.40
Nodes (5): AccountCreditHandler.cs, if(), ProcessCreditQueue(), ProcessCreditPayments(), AccountCreditHandler()

### Community 1686 - "Entity (Community 1686)"
Cohesion: 0.70
Nodes (5): QuadTreeItem.cs, QuadTreeItem.cs, Remove(), Perpetuum.Collections.Spatial, QuadTreeItem()

### Community 1751 - "Entity (Community 1751)"
Cohesion: 0.70
Nodes (5): CorporationListMyApplications.cs, CorporationListMyApplications.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationListMyApplications

### Community 1750 - "Entity (Community 1750)"
Cohesion: 0.70
Nodes (5): CorporationLogHistory.cs, CorporationLogHistory.cs, CorporationLogHistory, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1749 - "Entity (Community 1749)"
Cohesion: 0.70
Nodes (5): CorporationMemberRoleHistory.cs, CorporationMemberRoleHistory.cs, HandleRequest(), Perpetuum.RequestHandlers.Corporations, CorporationMemberRoleHistory()

### Community 1752 - "Entity (Community 1752)"
Cohesion: 0.70
Nodes (5): CorporationListApplications.cs, CorporationListApplications.cs, CorporationListApplications, Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2008 - "Entity (Community 2008)"
Cohesion: 0.70
Nodes (5): ServerShutDown.cs, ServerShutDown.cs, HandleRequest(), ServerShutDown(), Perpetuum.RequestHandlers

### Community 2005 - "Entity (Community 2005)"
Cohesion: 0.70
Nodes (5): SetMaxUserCount.cs, SetMaxUserCount.cs, SetMaxUserCount(), HandleRequest(), Perpetuum.RequestHandlers

### Community 2006 - "Entity (Community 2006)"
Cohesion: 0.70
Nodes (5): RobotTemplateRelationPanelViewModel.cs, RobotTemplateRelationPanelViewModel.cs, LoadFromClone(), Perpetuum.AdminTool.NewRobot, RobotTemplateRelationData()

### Community 2007 - "Entity (Community 2007)"
Cohesion: 0.40
Nodes (5): SocialFriendRequest.cs, switch(), Perpetuum.RequestHandlers.Socials, HandleRequest(), SocialFriendRequest

### Community 1643 - "Entity (Community 1643)"
Cohesion: 0.70
Nodes (5): ProximityProbeGetRegistrationInfo.cs, ProximityProbeGetRegistrationInfo.cs, Perpetuum.RequestHandlers, ProximityProbeGetRegistrationInfo(), HandleRequest()

### Community 1641 - "Entity (Community 1641)"
Cohesion: 0.70
Nodes (5): ProductionQueryLineNextRound.cs, ProductionQueryLineNextRound.cs, HandleRequest(), ProductionQueryLineNextRound(), Perpetuum.RequestHandlers.Production

### Community 1642 - "Entity (Community 1642)"
Cohesion: 0.70
Nodes (5): ProductionSpawnComponents.cs, ProductionSpawnComponents.cs, HandleRequest(), ProductionSpawnComponents(), Perpetuum.RequestHandlers.Production

### Community 1917 - "Entity (Community 1917)"
Cohesion: 0.70
Nodes (5): UnitOptionalProperty.cs, UnitOptionalProperty.cs, PropertyOnPropertyChanged(), Perpetuum.Units, UnitOptionalProperty()

### Community 1918 - "Entity (Community 1918)"
Cohesion: 0.70
Nodes (5): ObjectHelper.cs, ObjectHelper.cs, return(), CombineHashCodes(), Perpetuum

### Community 1919 - "Entity (Community 1919)"
Cohesion: 0.40
Nodes (5): ConnectionActivity.cs, Touch(), IsSilentForLongerThan(), Perpetuum.Network, ConnectionActivity()

### Community 1916 - "Entity (Community 1916)"
Cohesion: 0.70
Nodes (5): ArmorMaxProperty.cs, ArmorMaxProperty.cs, OnAfterPropertyChanging(), Perpetuum.Units.UnitProperties, ArmorMaxProperty()

### Community 1920 - "Entity (Community 1920)"
Cohesion: 0.40
Nodes (5): TacticalRemoteControllerModule.cs, if(), Perpetuum.Modules, SetupEffect(), CreateAndConfigureRcu()

### Community 1588 - "Entity (Community 1588)"
Cohesion: 0.70
Nodes (5): ExtensionPrerequireList.cs, ExtensionPrerequireList.cs, HandleRequest(), Perpetuum.RequestHandlers.Extensions, ExtensionPrerequireList()

### Community 1586 - "Entity (Community 1586)"
Cohesion: 0.70
Nodes (5): ExtensionLearntList.cs, ExtensionLearntList.cs, ExtensionLearntList, Perpetuum.RequestHandlers.Extensions, HandleRequest()

### Community 1585 - "Entity (Community 1585)"
Cohesion: 0.70
Nodes (5): ProductionGetInsurance.cs, ProductionGetInsurance.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionGetInsurance

### Community 1587 - "Entity (Community 1587)"
Cohesion: 0.40
Nodes (5): DynamicProperty.cs, Clear(), OnPropertyChanging(), Perpetuum.EntityFramework, if()

### Community 1629 - "Entity (Community 1629)"
Cohesion: 0.40
Nodes (5): TurretAI.cs, AttackHostile(), WriteLog(), ToInactiveAI(), Exit()

### Community 1628 - "Entity (Community 1628)"
Cohesion: 0.70
Nodes (5): StandingHistory.cs, StandingHistory.cs, Perpetuum.RequestHandlers.Standings, StandingHistory(), HandleRequest()

### Community 1627 - "Entity (Community 1627)"
Cohesion: 0.70
Nodes (5): TeleportList.cs, TeleportList.cs, TeleportList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 1630 - "Entity (Community 1630)"
Cohesion: 0.70
Nodes (5): AutoActivatedTypesModule.cs, AutoActivatedTypesModule.cs, Load(), Perpetuum.Bootstrapper.Modules, AutoActivatedTypesModule

### Community 1551 - "Entity (Community 1551)"
Cohesion: 0.70
Nodes (5): DecorCategoryList.cs, DecorCategoryList.cs, HandleRequest(), DecorCategoryList, Perpetuum.RequestHandlers

### Community 1549 - "Entity (Community 1549)"
Cohesion: 0.70
Nodes (5): CorporationRoleHistory.cs, CorporationRoleHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationRoleHistory()

### Community 1550 - "Entity (Community 1550)"
Cohesion: 0.70
Nodes (5): RelayClose.cs, RelayClose.cs, RelayClose(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1552 - "Entity (Community 1552)"
Cohesion: 0.40
Nodes (5): AutoMarketStatisticsViewModel.cs, OnIsLoadingChanged(), if(), catch(), foreach()

### Community 1682 - "Entity (Community 1682)"
Cohesion: 0.70
Nodes (5): GameTimeObserver.cs, GameTimeObserver.cs, OnNext(), GameTimeObserver(), Perpetuum.Services.Daytime

### Community 1684 - "Entity (Community 1684)"
Cohesion: 0.70
Nodes (5): HighScore.cs, HighScore.cs, ToDictionary(), HighScore(), Perpetuum.Services.HighScores

### Community 1683 - "Entity (Community 1683)"
Cohesion: 0.70
Nodes (5): IGameTimeService.cs, IGameTimeService.cs, IGameTimeService, Perpetuum.Services.Daytime, GetCurrentDayTime()

### Community 1748 - "Entity (Community 1748)"
Cohesion: 0.70
Nodes (5): CorporationNameHistory.cs, CorporationNameHistory.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationNameHistory

### Community 1747 - "Entity (Community 1747)"
Cohesion: 0.70
Nodes (5): CorporationTransactionHistory.cs, CorporationTransactionHistory.cs, CorporationTransactionHistory, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1746 - "Entity (Community 1746)"
Cohesion: 0.70
Nodes (5): EPBonusEvent.cs, EPBonusEvent.cs, Perpetuum.RequestHandlers, HandleRequest(), EPBonusEvent()

### Community 1928 - "Entity (Community 1928)"
Cohesion: 0.40
Nodes (5): FreeRoamingPathFinder.cs, FreeRoamingPathFinder(), catch(), if(), Node()

### Community 1924 - "Entity (Community 1924)"
Cohesion: 0.40
Nodes (5): CorePumpHandler.cs, TransferToConnections(), ICorePumpHandler, AddToDictionary(), Perpetuum.Zones.PBS

### Community 1925 - "Entity (Community 1925)"
Cohesion: 0.70
Nodes (5): FieldEccmEffectGeneratorDeployer.cs, FieldEccmEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldEccmEffectGeneratorDeployer()

### Community 1926 - "Entity (Community 1926)"
Cohesion: 0.40
Nodes (5): ConstructionAmmoHelpers.cs, BuildConstructionAmmoLoot(), GetByLevel(), return(), if()

### Community 1927 - "Entity (Community 1927)"
Cohesion: 0.40
Nodes (5): PseudoThreatManager.cs, lock(), CleanExpiredThreats(), PseudoThreatManager(), foreach()

### Community 2017 - "Entity (Community 2017)"
Cohesion: 0.70
Nodes (5): GoodiePackList.cs, GoodiePackList.cs, HandleRequest(), GoodiePackList(), Perpetuum.RequestHandlers

### Community 2014 - "Entity (Community 2014)"
Cohesion: 0.70
Nodes (5): YellowPagesGet.cs, YellowPagesGet.cs, HandleRequest(), YellowPagesGet(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2015 - "Entity (Community 2015)"
Cohesion: 0.70
Nodes (5): FreshNewsCount.cs, FreshNewsCount.cs, HandleRequest(), Perpetuum.RequestHandlers, FreshNewsCount

### Community 2013 - "Entity (Community 2013)"
Cohesion: 0.70
Nodes (5): NullLogger.cs, NullLogger.cs, Perpetuum.Log.Loggers, NullLogger, Log()

### Community 2016 - "Entity (Community 2016)"
Cohesion: 0.70
Nodes (5): IIDGenerator.cs, IIDGenerator.cs, GetNextID(), IIDGenerator, Perpetuum.IDGenerators

### Community 1837 - "Entity (Community 1837)"
Cohesion: 0.70
Nodes (5): ChannelBan.cs, ChannelBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelBan()

### Community 1838 - "Entity (Community 1838)"
Cohesion: 0.70
Nodes (5): AllianceRoleHistory.cs, AllianceRoleHistory.cs, AllianceRoleHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1836 - "Entity (Community 1836)"
Cohesion: 0.70
Nodes (5): ChannelList.cs, ChannelList.cs, Perpetuum.RequestHandlers.Channels, ChannelList(), HandleRequest()

### Community 1839 - "Entity (Community 1839)"
Cohesion: 0.70
Nodes (5): AllianceGetMyInfo.cs, AllianceGetMyInfo.cs, AllianceGetMyInfo, HandleRequest(), Perpetuum.RequestHandlers

### Community 1765 - "Entity (Community 1765)"
Cohesion: 0.40
Nodes (5): DefaultLogEventFormatter.cs, Format(), DefaultLogEventFormatter, Perpetuum.Log.Formatters, switch()

### Community 1766 - "Entity (Community 1766)"
Cohesion: 0.70
Nodes (5): LinkedListExtensions.cs, LinkedListExtensions.cs, if(), Perpetuum, while()

### Community 1764 - "Entity (Community 1764)"
Cohesion: 0.70
Nodes (5): ILogger.cs, ILogger.cs, Perpetuum.Log, ILogger, Log()

### Community 1573 - "Entity (Community 1573)"
Cohesion: 0.70
Nodes (5): ISelector.cs, ISelector.cs, Perpetuum.Selectors, ISelector, GetNext()

### Community 1575 - "Entity (Community 1575)"
Cohesion: 0.70
Nodes (5): CorporationVoteList.cs, CorporationVoteList.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationVoteList

### Community 1574 - "Entity (Community 1574)"
Cohesion: 0.40
Nodes (5): DrawMissionTargetLog.cs, foreach(), DrawAllTargetsOnZone(), DrawEntriesOnBitmap(), if()

### Community 1733 - "Entity (Community 1733)"
Cohesion: 0.70
Nodes (5): IRequest.cs, IRequest.cs, Perpetuum.Host.Requests, IZoneRequest, IRequest

### Community 1734 - "Entity (Community 1734)"
Cohesion: 0.70
Nodes (5): MarketGetState.cs, MarketGetState.cs, HandleRequest(), MarketGetState(), Perpetuum.RequestHandlers.Markets

### Community 1732 - "Entity (Community 1732)"
Cohesion: 0.70
Nodes (5): ProductionFacilityOnOff.cs, ProductionFacilityOnOff.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityOnOff()

### Community 2032 - "Entity (Community 2032)"
Cohesion: 0.70
Nodes (5): MissionListRunning.cs, MissionListRunning.cs, Perpetuum.RequestHandlers.Missions, MissionListRunning(), HandleRequest()

### Community 2030 - "Entity (Community 2030)"
Cohesion: 0.40
Nodes (5): EconomyRepository.cs, EconomyRepository(), if(), return(), using()

### Community 2031 - "Entity (Community 2031)"
Cohesion: 0.70
Nodes (5): CharactersOnline.cs, CharactersOnline.cs, CharactersOnline(), Perpetuum.RequestHandlers.AdminTools, HandleRequest()

### Community 2029 - "Entity (Community 2029)"
Cohesion: 0.70
Nodes (5): AllianceGetDefaults.cs, AllianceGetDefaults.cs, HandleRequest(), Perpetuum.RequestHandlers, AllianceGetDefaults()

### Community 2028 - "Entity (Community 2028)"
Cohesion: 0.70
Nodes (5): AutoMarketTradeListView.xaml.cs, AutoMarketTradeListView.xaml.cs, Perpetuum.AdminTool.Views, OnAddItemClick(), AutoMarketTradeListView()

### Community 2027 - "Entity (Community 2027)"
Cohesion: 0.70
Nodes (5): NoxEffect.cs, NoxEffect.cs, NoxEffect, Perpetuum.Zones.Effects, GetTargets()

### Community 1561 - "Entity (Community 1561)"
Cohesion: 0.40
Nodes (5): AnonymousEnlistmentNotification.cs, _onCompleted(), _onRollback(), AnonymousEnlistmentNotification(), Create()

### Community 1559 - "Entity (Community 1559)"
Cohesion: 0.40
Nodes (5): CustomDictionary.cs, catch(), Perpetuum, ICustomDictionary, GetDictionary()

### Community 1560 - "Entity (Community 1560)"
Cohesion: 0.40
Nodes (5): MiningAmmo.cs, MiningCycleTimeModifierProperty(), MiningAmmo(), MiningAmmoModifier(), if()

### Community 1558 - "Entity (Community 1558)"
Cohesion: 0.70
Nodes (5): IConvertible.cs, IConvertible.cs, Perpetuum.Converters, IConvertible, ConvertTo()

### Community 1828 - "Entity (Community 1828)"
Cohesion: 0.70
Nodes (5): CharacterGetMyProfile.cs, CharacterGetMyProfile.cs, HandleRequest(), CharacterGetMyProfile, Perpetuum.RequestHandlers.Characters

### Community 1826 - "Entity (Community 1826)"
Cohesion: 0.70
Nodes (5): CharacterListNpcDeath.cs, CharacterListNpcDeath.cs, Perpetuum.RequestHandlers.Characters, CharacterListNpcDeath, HandleRequest()

### Community 1827 - "Entity (Community 1827)"
Cohesion: 0.70
Nodes (5): CharacterGetNote.cs, CharacterGetNote.cs, CharacterGetNote, HandleRequest(), Perpetuum.RequestHandlers.Characters

### Community 1829 - "Entity (Community 1829)"
Cohesion: 0.70
Nodes (5): CharacterForceDisconnect.cs, CharacterForceDisconnect.cs, Perpetuum.RequestHandlers.Characters, CharacterForceDisconnect(), HandleRequest()

### Community 1832 - "Entity (Community 1832)"
Cohesion: 0.70
Nodes (5): ChannelSetTopic.cs, ChannelSetTopic.cs, HandleRequest(), ChannelSetTopic(), Perpetuum.RequestHandlers.Channels

### Community 1830 - "Entity (Community 1830)"
Cohesion: 0.70
Nodes (5): CharacterForceDeselect.cs, CharacterForceDeselect.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterForceDeselect()

### Community 1831 - "Entity (Community 1831)"
Cohesion: 0.70
Nodes (5): CharacterDeselect.cs, CharacterDeselect.cs, CharacterDeselect(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1930 - "Entity (Community 1930)"
Cohesion: 0.70
Nodes (5): IRandomFlockReader.cs, IRandomFlockReader.cs, GetByPresence(), Perpetuum.Zones.NpcSystem.Presences, IRandomFlockReader

### Community 1931 - "Entity (Community 1931)"
Cohesion: 0.40
Nodes (5): DirectPresence.cs, CreateAndAddFlock(), DoSelectNpcsFromPool(), if(), DoStrictDefinitionFlocks()

### Community 1717 - "Entity (Community 1717)"
Cohesion: 0.70
Nodes (5): ChannelSetPassword.cs, ChannelSetPassword.cs, Perpetuum.RequestHandlers.Channels, HandleRequest(), ChannelSetPassword()

### Community 1715 - "Entity (Community 1715)"
Cohesion: 0.40
Nodes (5): ProductionDataAccess.cs, GetDecalibration(), if(), foreach(), ProductionDataAccess()

### Community 1716 - "Entity (Community 1716)"
Cohesion: 0.70
Nodes (5): CharacterCorporationHistory.cs, CharacterCorporationHistory.cs, CharacterCorporationHistory, Perpetuum.RequestHandlers, HandleRequest()

### Community 1932 - "Entity (Community 1932)"
Cohesion: 0.70
Nodes (5): NpcEp.cs, NpcEp.cs, GetEpForNpc(), if(), Perpetuum.Zones.NpcSystem

### Community 1929 - "Entity (Community 1929)"
Cohesion: 0.70
Nodes (5): IRandomFlockSelector.cs, IRandomFlockSelector.cs, Perpetuum.Zones.NpcSystem.Presences, IRandomFlockSelector, SelectRandomFlockByPresence()

### Community 1589 - "Entity (Community 1589)"
Cohesion: 0.40
Nodes (5): ExtensionRemoveLevel.cs, HandleRequest_old(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), using()

### Community 1590 - "Entity (Community 1590)"
Cohesion: 0.70
Nodes (5): ModuloBasedSelector.cs, ModuloBasedSelector.cs, Perpetuum.Selectors, ModuloBasedSelector(), GetNext()

### Community 1535 - "Entity (Community 1535)"
Cohesion: 0.70
Nodes (5): EventMessageSimple.cs, EventMessageSimple.cs, GetMessage(), EventMessageSimple(), Perpetuum.Services.EventServices.EventMessages

### Community 1536 - "Entity (Community 1536)"
Cohesion: 0.70
Nodes (5): SpawnPortalMessage.cs, SpawnPortalMessage.cs, ToString(), Perpetuum.Services.EventServices.EventMessages, SpawnPortalMessage()

### Community 1534 - "Entity (Community 1534)"
Cohesion: 0.70
Nodes (5): MissionData.cs, MissionData.cs, MissionData(), Perpetuum.RequestHandlers.Missions, HandleRequest()

### Community 2009 - "Entity (Community 2009)"
Cohesion: 0.70
Nodes (5): LongIDGenerator.cs, LongIDGenerator.cs, Perpetuum.IDGenerators, LongIDGenerator, GetNextID()

### Community 2010 - "Entity (Community 2010)"
Cohesion: 0.40
Nodes (5): ExtensionResetCharacter.cs, using(), Perpetuum.RequestHandlers.Extensions, HandleRequest(), foreach()

### Community 2011 - "Entity (Community 2011)"
Cohesion: 0.40
Nodes (5): SensorBoosterModule.cs, if(), SetupEffect(), Perpetuum.Modules.EffectModules, AcceptVisitor()

### Community 2012 - "Entity (Community 2012)"
Cohesion: 0.70
Nodes (5): IntIDGenerator.cs, IntIDGenerator.cs, GetNextID(), Perpetuum.IDGenerators, IntIDGenerator()

### Community 1811 - "Entity (Community 1811)"
Cohesion: 0.40
Nodes (5): ZoneSetBaseDetails.cs, HandleRequest(), using(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 1812 - "Entity (Community 1812)"
Cohesion: 0.70
Nodes (5): ZoneSelfDestruct.cs, ZoneSelfDestruct.cs, ZoneSelfDestruct(), HandleRequest(), Perpetuum.RequestHandlers

### Community 1810 - "Entity (Community 1810)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogEvent.cs, AccountTransactionLogEvent.cs, Perpetuum.Accounting, AccountTransactionLogEvent(), ToDictionary()

### Community 2067 - "Entity (Community 2067)"
Cohesion: 0.40
Nodes (5): NormalRoamingPathFinder.cs, NormalRoamingPathFinder(), Node(), return(), if()

### Community 2068 - "Entity (Community 2068)"
Cohesion: 0.70
Nodes (5): AmmoProperty.cs, AmmoProperty.cs, CalculateValue(), Perpetuum.Items.Ammos, AmmoProperty()

### Community 2036 - "Entity (Community 2036)"
Cohesion: 0.70
Nodes (5): BeamPacketBuilder.cs, BeamPacketBuilder.cs, BeamPacketBuilder(), Build(), Perpetuum.Zones.Beams

### Community 2034 - "Entity (Community 2034)"
Cohesion: 0.70
Nodes (5): MissionReloadCache.cs, MissionReloadCache.cs, HandleRequest(), Perpetuum.RequestHandlers.Missions, MissionReloadCache()

### Community 2035 - "Entity (Community 2035)"
Cohesion: 0.70
Nodes (5): MtProductPriceList.cs, MtProductPriceList.cs, MtProductPriceList(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2033 - "Entity (Community 2033)"
Cohesion: 0.40
Nodes (5): AttackCombatDroneAI.cs, AttackCombatDroneAI(), if(), WriteLog(), ReturnToHomePosition()

### Community 1711 - "Entity (Community 1711)"
Cohesion: 0.70
Nodes (5): ZoneSwitchDegrade.cs, ZoneSwitchDegrade.cs, ZoneSwitchDegrade, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1709 - "Entity (Community 1709)"
Cohesion: 0.70
Nodes (5): AccountList.cs, AccountList.cs, HandleRequest(), Perpetuum.RequestHandlers, AccountList()

### Community 1708 - "Entity (Community 1708)"
Cohesion: 0.70
Nodes (5): AccountGetTransactionHistory.cs, AccountGetTransactionHistory.cs, HandleRequest(), AccountGetTransactionHistory(), Perpetuum.RequestHandlers

### Community 1710 - "Entity (Community 1710)"
Cohesion: 0.70
Nodes (5): ZoneServerMessage.cs, ZoneServerMessage.cs, ZoneServerMessage, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1610 - "Entity (Community 1610)"
Cohesion: 0.70
Nodes (5): ZoneUpdateStructure.cs, ZoneUpdateStructure.cs, Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest(), ZoneUpdateStructure

### Community 1611 - "Entity (Community 1611)"
Cohesion: 0.70
Nodes (5): GetExternalIPAddressResponseMessage.cs, GetExternalIPAddressResponseMessage.cs, if(), GetExternalIPAddressResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 1819 - "Entity (Community 1819)"
Cohesion: 0.70
Nodes (5): IDynamicProperty.cs, IDynamicProperty.cs, Clear(), Perpetuum.EntityFramework, IDynamicProperty

### Community 1820 - "Entity (Community 1820)"
Cohesion: 0.40
Nodes (5): MissileWeaponModule.cs, MissileWeaponModule(), if(), AddProperty(), ExplosionRadiusProperty()

### Community 1818 - "Entity (Community 1818)"
Cohesion: 0.70
Nodes (5): ZoneNpcFlockKill.cs, ZoneNpcFlockKill.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneNpcFlockKill

### Community 1787 - "Entity (Community 1787)"
Cohesion: 0.70
Nodes (5): ProductionCPRGForgeQuery.cs, ProductionCPRGForgeQuery.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionCPRGForgeQuery()

### Community 1785 - "Entity (Community 1785)"
Cohesion: 0.70
Nodes (5): ProductionReprocessQuery.cs, ProductionReprocessQuery.cs, Perpetuum.RequestHandlers.Production, ProductionReprocessQuery(), HandleRequest()

### Community 1786 - "Entity (Community 1786)"
Cohesion: 0.70
Nodes (5): ProductionFacilityInfo.cs, ProductionFacilityInfo.cs, HandleRequest(), ProductionFacilityInfo(), Perpetuum.RequestHandlers.Production

### Community 1847 - "Entity (Community 1847)"
Cohesion: 0.40
Nodes (5): CombatDrone.cs, IsCommandBotPrimaryLock(), if(), CombatDrone(), IsHostile()

### Community 1845 - "Entity (Community 1845)"
Cohesion: 0.40
Nodes (5): IntervalLayerSaver.cs, Perpetuum.Zones.Terrains, Stop(), Update(), Factory()

### Community 1846 - "Entity (Community 1846)"
Cohesion: 0.70
Nodes (5): ILayerAction.cs, ILayerAction.cs, Perpetuum.Zones.Terrains, ILayerAction, Execute()

### Community 1633 - "Entity (Community 1633)"
Cohesion: 0.70
Nodes (5): MtProductsModule.cs, MtProductsModule.cs, MtProductsModule, Load(), Perpetuum.Bootstrapper.Modules

### Community 1631 - "Entity (Community 1631)"
Cohesion: 0.70
Nodes (5): ChannelTypesModule.cs, ChannelTypesModule.cs, Perpetuum.Bootstrapper.Modules, ChannelTypesModule, Load()

### Community 1632 - "Entity (Community 1632)"
Cohesion: 0.70
Nodes (5): EffectsModule.cs, EffectsModule.cs, EffectsModule, Perpetuum.Bootstrapper.Modules, Load()

### Community 1784 - "Entity (Community 1784)"
Cohesion: 0.70
Nodes (5): ProximityProbeList.cs, ProximityProbeList.cs, Perpetuum.RequestHandlers, HandleRequest(), ProximityProbeList()

### Community 1782 - "Entity (Community 1782)"
Cohesion: 0.70
Nodes (5): SocialRequestHandler.cs, SocialRequestHandler.cs, HandleRequest(), CreateMessageToClient(), Perpetuum.RequestHandlers.Socials

### Community 1783 - "Entity (Community 1783)"
Cohesion: 0.70
Nodes (5): ServerShutDownCancel.cs, ServerShutDownCancel.cs, HandleRequest(), Perpetuum.RequestHandlers, ServerShutDownCancel()

### Community 1781 - "Entity (Community 1781)"
Cohesion: 0.70
Nodes (5): SparkList.cs, SparkList.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), SparkList()

### Community 1859 - "Entity (Community 1859)"
Cohesion: 0.70
Nodes (5): LootHelper.cs, LootHelper.cs, Roll(), PinToString(), Perpetuum.Services.Looting

### Community 1856 - "Entity (Community 1856)"
Cohesion: 0.70
Nodes (5): IProductionDataAccess.cs, IProductionDataAccess.cs, GetDecalibration(), IProductionDataAccess, Perpetuum.Services.ProductionEngine

### Community 1857 - "Entity (Community 1857)"
Cohesion: 0.70
Nodes (5): IMarketRobotPriceWriter.cs, IMarketRobotPriceWriter.cs, WriteRobotPrices(), IMarketRobotPriceWriter, Perpetuum.Services.MarketEngine

### Community 1858 - "Entity (Community 1858)"
Cohesion: 0.40
Nodes (5): MailHandler.cs, SendMail(), SendWelcomeMail(), MailEventReport(), if()

### Community 1996 - "Entity (Community 1996)"
Cohesion: 0.70
Nodes (5): CorporationDocumentMonitor.cs, CorporationDocumentMonitor.cs, Perpetuum.RequestHandlers.Corporations, CorporationDocumentMonitor, HandleRequest()

### Community 1995 - "Entity (Community 1995)"
Cohesion: 0.70
Nodes (5): IntrusionGetPauseTime.cs, IntrusionGetPauseTime.cs, IntrusionGetPauseTime, HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 1998 - "Entity (Community 1998)"
Cohesion: 0.70
Nodes (5): CorporationDocumentRegisterSet.cs, CorporationDocumentRegisterSet.cs, HandleRequest(), CorporationDocumentRegisterSet, Perpetuum.RequestHandlers.Corporations

### Community 1997 - "Entity (Community 1997)"
Cohesion: 0.40
Nodes (5): IntRange.cs, return(), if(), Perpetuum, GetHashCode()

### Community 2053 - "Entity (Community 2053)"
Cohesion: 0.70
Nodes (5): MarketSetState.cs, MarketSetState.cs, MarketSetState(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2055 - "Entity (Community 2055)"
Cohesion: 0.70
Nodes (5): CharacterClearHomeBase.cs, CharacterClearHomeBase.cs, HandleRequest(), Perpetuum.RequestHandlers.Characters, CharacterClearHomeBase

### Community 2052 - "Entity (Community 2052)"
Cohesion: 0.70
Nodes (5): MarketGetMyItems.cs, MarketGetMyItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, MarketGetMyItems()

### Community 2054 - "Entity (Community 2054)"
Cohesion: 0.70
Nodes (5): ChannelTalk.cs, ChannelTalk.cs, HandleRequest(), ChannelTalk(), Perpetuum.RequestHandlers.Channels

### Community 1644 - "Entity (Community 1644)"
Cohesion: 0.40
Nodes (5): MineralScanResultBuilder.cs, Perpetuum.Zones.Scanning.Results, Create(), Build(), foreach()

### Community 1645 - "Entity (Community 1645)"
Cohesion: 0.70
Nodes (5): LiquidLayer.cs, LiquidLayer.cs, LiquidLayer(), Perpetuum.Zones.Terrains.Materials.Minerals, AcceptVisitor()

### Community 1699 - "Entity (Community 1699)"
Cohesion: 0.40
Nodes (5): DictionaryExtensions.cs, ToInsertString(), return(), Remove(), Perpetuum

### Community 1698 - "Entity (Community 1698)"
Cohesion: 0.70
Nodes (5): CharacterCorrectNick.cs, CharacterCorrectNick.cs, CharacterCorrectNick(), Perpetuum.RequestHandlers.Characters, HandleRequest()

### Community 1700 - "Entity (Community 1700)"
Cohesion: 0.70
Nodes (5): ItemDeployerHelper.cs, ItemDeployerHelper.cs, Perpetuum.Deployers, ItemDeployerHelper(), GetDeployerItemDefinition()

### Community 1714 - "Entity (Community 1714)"
Cohesion: 0.40
Nodes (5): ProductionDataAccessExtensions.cs, if(), GetResearchLevel(), GetCalibrationDefault(), foreach()

### Community 1712 - "Entity (Community 1712)"
Cohesion: 0.70
Nodes (5): ServerInfoGet.cs, ServerInfoGet.cs, HandleRequest(), Perpetuum.RequestHandlers.AdminTools, ServerInfoGet()

### Community 1713 - "Entity (Community 1713)"
Cohesion: 0.70
Nodes (5): ProductionDecalibration.cs, ProductionDecalibration.cs, ProductionDecalibration(), DistortionMultiplier(), Perpetuum.Services.ProductionEngine

### Community 1601 - "Entity (Community 1601)"
Cohesion: 0.70
Nodes (5): RawSqlChange.cs, RawSqlChange.cs, ToSql(), RawSqlChange(), Perpetuum.AdminTool.Editing

### Community 1600 - "Entity (Community 1600)"
Cohesion: 0.40
Nodes (5): ShiftedConsumerTimer.cs, Perpetuum.Timers, Reset(), Update(), if()

### Community 1602 - "Entity (Community 1602)"
Cohesion: 0.40
Nodes (5): TemplateChanges.cs, ComputeChanges(), ComputeDeleteChanges(), Perpetuum.AdminTool.Editing, StringEqualsNullSafe()

### Community 1603 - "Entity (Community 1603)"
Cohesion: 0.40
Nodes (5): CategoryFlagsNode.cs, CategoryFlagsNode, Perpetuum.AdminTool.Entities, ContainsOrEquals(), ParentOf()

### Community 1571 - "Entity (Community 1571)"
Cohesion: 0.70
Nodes (5): TriggerMissionStructure.cs, TriggerMissionStructure.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), TriggerMissionStructure

### Community 1572 - "Entity (Community 1572)"
Cohesion: 0.70
Nodes (5): TransportAssignmentRunning.cs, TransportAssignmentRunning.cs, HandleRequest(), TransportAssignmentRunning, Perpetuum.RequestHandlers.TransportAssignments

### Community 1570 - "Entity (Community 1570)"
Cohesion: 0.70
Nodes (5): TransportAssignmentLog.cs, TransportAssignmentLog.cs, Perpetuum.RequestHandlers.TransportAssignments, TransportAssignmentLog, HandleRequest()

### Community 1546 - "Entity (Community 1546)"
Cohesion: 0.40
Nodes (5): TransactionLogEventBuilder.cs, SetContainer(), SetItem(), SetInvolvedCorporation(), SetCorporation()

### Community 1544 - "Entity (Community 1544)"
Cohesion: 0.70
Nodes (5): MarketItemList.cs, MarketItemList.cs, HandleRequest(), MarketItemList(), Perpetuum.RequestHandlers.Markets

### Community 1545 - "Entity (Community 1545)"
Cohesion: 0.70
Nodes (5): ResponseMessageBase.cs, ResponseMessageBase.cs, Open.Nat.Upnp, GetNode(), ResponseMessageBase()

### Community 1809 - "Entity (Community 1809)"
Cohesion: 0.70
Nodes (5): AccountTransactionLogger.cs, AccountTransactionLogger.cs, Perpetuum.Accounting, AccountTransactionLogger, BuildCommand()

### Community 1807 - "Entity (Community 1807)"
Cohesion: 0.70
Nodes (5): Commands.cs, Commands.cs, Perpetuum, Commands(), GetCommandByText()

### Community 1808 - "Entity (Community 1808)"
Cohesion: 0.70
Nodes (5): CharacterProfile.cs, CharacterProfile.cs, ToDictionary(), Perpetuum.Accounting.Characters, CharacterProfile

### Community 1599 - "Entity (Community 1599)"
Cohesion: 0.70
Nodes (5): IPendingChange.cs, IPendingChange.cs, ToSql(), Perpetuum.AdminTool.Editing, IPendingChange

### Community 1598 - "Entity (Community 1598)"
Cohesion: 0.40
Nodes (5): RobotSqlBuilder.cs, Perpetuum.AdminTool.NewRobot, StripPartRefKeys(), Build(), RawSqlChange()

### Community 2026 - "Entity (Community 2026)"
Cohesion: 0.40
Nodes (5): BufferedLogger.cs, Perpetuum.Log.Loggers, BufferedLogger(), Dispose(), Log()

### Community 2023 - "Entity (Community 2023)"
Cohesion: 0.40
Nodes (5): NpcReinforcements.cs, for(), NpcReinforcements(), NotImplementedException(), GetNextPresence()

### Community 2024 - "Entity (Community 2024)"
Cohesion: 0.70
Nodes (5): SafeSpawnPoint.cs, SafeSpawnPoint.cs, Perpetuum.Zones.NpcSystem.SafeSpawnPoints, SafeSpawnPoint, ToDictionary()

### Community 2025 - "Entity (Community 2025)"
Cohesion: 0.40
Nodes (5): CharacterCreate.cs, Perpetuum.RequestHandlers.Characters, _characterFactory(), HandleRequest(), CreateNewCharacter()

### Community 1555 - "Entity (Community 1555)"
Cohesion: 0.70
Nodes (5): GetCommands.cs, GetCommands.cs, HandleRequest(), GetCommands, Perpetuum.RequestHandlers

### Community 1553 - "Entity (Community 1553)"
Cohesion: 0.40
Nodes (5): EffectModule.cs, SetupEffect(), OnApplyingEffect(), EffectModule(), if()

### Community 1554 - "Entity (Community 1554)"
Cohesion: 0.70
Nodes (5): ProductionRefineQuery.cs, ProductionRefineQuery.cs, HandleRequest(), ProductionRefineQuery(), Perpetuum.RequestHandlers.Production

### Community 1569 - "Entity (Community 1569)"
Cohesion: 0.70
Nodes (5): GetEnums.cs, GetEnums.cs, HandleRequest(), Perpetuum.RequestHandlers, GetEnums

### Community 1568 - "Entity (Community 1568)"
Cohesion: 0.70
Nodes (5): Quit.cs, Quit.cs, Perpetuum.RequestHandlers, HandleRequest(), Quit

### Community 1689 - "Entity (Community 1689)"
Cohesion: 0.70
Nodes (5): CorporationDocumentUnmonitor.cs, CorporationDocumentUnmonitor.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), CorporationDocumentUnmonitor

### Community 1690 - "Entity (Community 1690)"
Cohesion: 0.70
Nodes (5): ZoneGetBuildings.cs, ZoneGetBuildings.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneGetBuildings

### Community 1556 - "Entity (Community 1556)"
Cohesion: 0.40
Nodes (5): TransactionExtensions.cs, OnCommited(), Perpetuum.Data, if(), catch()

### Community 1557 - "Entity (Community 1557)"
Cohesion: 0.70
Nodes (5): IConverter.cs, IConverter.cs, Perpetuum.Converters, Convert(), IConverter

### Community 1651 - "Entity (Community 1651)"
Cohesion: 0.40
Nodes (5): MappingException.cs, GetObjectData(), ArgumentNullException(), if(), Open.Nat.Exceptions

### Community 1652 - "Entity (Community 1652)"
Cohesion: 0.70
Nodes (5): UseItem.cs, UseItem.cs, UseItem, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1650 - "Entity (Community 1650)"
Cohesion: 0.70
Nodes (5): GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances.cs, GetStandingForDefaultAlliances(), Perpetuum.RequestHandlers.Standings, HandleRequest()

### Community 1562 - "Entity (Community 1562)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorMiningAmountProperty.cs, RemoteCommandTranslatorMiningAmountProperty.cs, Perpetuum.Modules.ModuleProperties, CalculateValue(), RemoteCommandTranslatorMiningAmountProperty()

### Community 1563 - "Entity (Community 1563)"
Cohesion: 0.70
Nodes (5): GetDistances.cs, GetDistances.cs, GetDistances, Perpetuum.RequestHandlers, HandleRequest()

### Community 1755 - "Entity (Community 1755)"
Cohesion: 0.70
Nodes (5): CorporationCharacterInvite.cs, CorporationCharacterInvite.cs, CorporationCharacterInvite(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 1754 - "Entity (Community 1754)"
Cohesion: 0.70
Nodes (5): CorporationHangarClose.cs, CorporationHangarClose.cs, HandleRequest(), CorporationHangarClose(), Perpetuum.RequestHandlers.Corporations

### Community 1753 - "Entity (Community 1753)"
Cohesion: 0.70
Nodes (5): CorporationHangarLogList.cs, CorporationHangarLogList.cs, CorporationHangarLogList, HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1580 - "Entity (Community 1580)"
Cohesion: 0.70
Nodes (5): GetResearchLevels.cs, GetResearchLevels.cs, GetResearchLevels(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1581 - "Entity (Community 1581)"
Cohesion: 0.70
Nodes (5): ProductionCPRGInfo.cs, ProductionCPRGInfo.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionCPRGInfo()

### Community 1582 - "Entity (Community 1582)"
Cohesion: 0.70
Nodes (5): ProductionFacilityDescription.cs, ProductionFacilityDescription.cs, Perpetuum.RequestHandlers.Production, HandleRequest(), ProductionFacilityDescription()

### Community 1604 - "Entity (Community 1604)"
Cohesion: 0.70
Nodes (5): SqlExportBuilder.cs, SqlExportBuilder.cs, Perpetuum.AdminTool.Export, DeclareIdVar(), IfNotExistsInsert()

### Community 1605 - "Entity (Community 1605)"
Cohesion: 0.70
Nodes (5): DbProbe.cs, DbProbe.cs, catch(), Perpetuum.AdminTool.Data, return()

### Community 1678 - "Entity (Community 1678)"
Cohesion: 0.70
Nodes (5): MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent.cs, MarketTaxChangeLogEvent(), ToDictionary(), Perpetuum.Services.MarketEngine

### Community 1676 - "Entity (Community 1676)"
Cohesion: 0.70
Nodes (5): CorporationBulletinStart.cs, CorporationBulletinStart.cs, CorporationBulletinStart(), HandleRequest(), Perpetuum.RequestHandlers.Corporations

### Community 1675 - "Entity (Community 1675)"
Cohesion: 0.70
Nodes (5): ZoneListPresences.cs, ZoneListPresences.cs, Perpetuum.RequestHandlers.Zone, ZoneListPresences, HandleRequest()

### Community 1677 - "Entity (Community 1677)"
Cohesion: 0.70
Nodes (5): CorporationDocumentConfig.cs, CorporationDocumentConfig.cs, CorporationDocumentConfig(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2048 - "Entity (Community 2048)"
Cohesion: 0.70
Nodes (5): ILogEventFormatter.cs, ILogEventFormatter.cs, Format(), Perpetuum.Log, ILogEventFormatter

### Community 2050 - "Entity (Community 2050)"
Cohesion: 0.70
Nodes (5): MissionListAgents.cs, MissionListAgents.cs, HandleRequest(), MissionListAgents(), Perpetuum.RequestHandlers.Missions

### Community 2049 - "Entity (Community 2049)"
Cohesion: 0.70
Nodes (5): IInterzonePresenceConfigurationReader.cs, IInterzonePresenceConfigurationReader.cs, GetAll(), Perpetuum.Zones.NpcSystem.Presences.InterzonePresences, IInterzonePresenceConfigurationReader

### Community 2051 - "Entity (Community 2051)"
Cohesion: 0.70
Nodes (5): ChannelGlobalMute.cs, ChannelGlobalMute.cs, HandleRequest(), ChannelGlobalMute, Perpetuum.RequestHandlers.Channels

### Community 2046 - "Entity (Community 2046)"
Cohesion: 0.70
Nodes (5): ProductionPrototypeQuery.cs, ProductionPrototypeQuery.cs, ProductionPrototypeQuery(), HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 2047 - "Entity (Community 2047)"
Cohesion: 0.70
Nodes (5): LoggerCache.cs, LoggerCache.cs, ILoggerCache, Perpetuum, LoggerCache()

### Community 1877 - "Entity (Community 1877)"
Cohesion: 0.70
Nodes (5): AnonymousDisposable.cs, AnonymousDisposable.cs, Perpetuum.Threading, _dispose(), AnonymousDisposable()

### Community 1875 - "Entity (Community 1875)"
Cohesion: 0.70
Nodes (5): TagHelper.cs, TagHelper.cs, Perpetuum.Units, if(), TagHelper

### Community 1876 - "Entity (Community 1876)"
Cohesion: 0.70
Nodes (5): IUnitVisibility.cs, IUnitVisibility.cs, IUnitVisibility, Perpetuum.Units, GetLineOfSight()

### Community 1878 - "Entity (Community 1878)"
Cohesion: 0.70
Nodes (5): SystemTools.cs, SystemTools.cs, if(), GetCallStack(), Perpetuum

### Community 1626 - "Entity (Community 1626)"
Cohesion: 0.70
Nodes (5): TradeCancel.cs, TradeCancel.cs, TradeCancel(), Perpetuum.RequestHandlers.Trades, HandleRequest()

### Community 1625 - "Entity (Community 1625)"
Cohesion: 0.70
Nodes (5): UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo.cs, UpnpNatDeviceInfo(), Open.Nat.Upnp, if()

### Community 1923 - "Entity (Community 1923)"
Cohesion: 0.40
Nodes (5): Terrain.cs, Perpetuum.Zones.Terrains, Terrain, GetMaterialLayer(), GetLayerByType()

### Community 1922 - "Entity (Community 1922)"
Cohesion: 0.40
Nodes (5): ZoneExtensions.Gang.cs, GetAlliedTurretsByPlayers(), foreach(), Perpetuum.Zones, GetGangMembersByGangId()

### Community 1921 - "Entity (Community 1921)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorRemoteRepairAmountProperty.cs, RemoteCommandTranslatorRemoteRepairAmountProperty.cs, Perpetuum.Modules.ModuleProperties, RemoteCommandTranslatorRemoteRepairAmountProperty(), CalculateValue()

### Community 1673 - "Entity (Community 1673)"
Cohesion: 0.70
Nodes (5): ZonePBSTest.cs, ZonePBSTest.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZonePBSTest

### Community 1674 - "Entity (Community 1674)"
Cohesion: 0.70
Nodes (5): BuilderExtensions.cs, BuilderExtensions.cs, Perpetuum.Builders, ProxyBuilder(), Build()

### Community 1833 - "Entity (Community 1833)"
Cohesion: 0.70
Nodes (5): ChannelRemoveBan.cs, ChannelRemoveBan.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelRemoveBan()

### Community 1834 - "Entity (Community 1834)"
Cohesion: 0.70
Nodes (5): ChannelListAll.cs, ChannelListAll.cs, HandleRequest(), Perpetuum.RequestHandlers.Channels, ChannelListAll()

### Community 1835 - "Entity (Community 1835)"
Cohesion: 0.70
Nodes (5): EntityEnvironmentDescription.cs, EntityEnvironmentDescription.cs, Perpetuum.Zones.Environments, EntityEnvironmentDescription, ToDictionary()

### Community 1547 - "Entity (Community 1547)"
Cohesion: 0.70
Nodes (5): MassMailNewCount.cs, MassMailNewCount.cs, MassMailNewCount, Perpetuum.RequestHandlers.Mails, HandleRequest()

### Community 1548 - "Entity (Community 1548)"
Cohesion: 0.70
Nodes (5): IDiscordPinStateRepository.cs, IDiscordPinStateRepository.cs, Perpetuum.Services.EventServices, IDiscordPinStateRepository, Upsert()

### Community 1912 - "Entity (Community 1912)"
Cohesion: 0.70
Nodes (5): SparkTeleport.cs, SparkTeleport.cs, ToDictionary(), Perpetuum.Services.Sparks.Teleports, SparkTeleport

### Community 1914 - "Entity (Community 1914)"
Cohesion: 0.40
Nodes (5): ZoneArtifactReader.cs, switch(), GetArtifacts(), foreach(), Perpetuum.Zones.Artifacts.Repositories

### Community 1913 - "Entity (Community 1913)"
Cohesion: 0.70
Nodes (5): IArtifactScanner.cs, IArtifactScanner.cs, Perpetuum.Zones.Artifacts.Scanners, Scan(), IArtifactScanner

### Community 1915 - "Entity (Community 1915)"
Cohesion: 0.40
Nodes (5): ArmorProperty.cs, Perpetuum.Units.UnitProperties, OnPropertyChanging(), CalculateValue(), CalculateArmorByPercentage()

### Community 1797 - "Entity (Community 1797)"
Cohesion: 0.40
Nodes (5): RobotInventoryTemplate.cs, foreach(), if(), Perpetuum.Items.Templates, OnBuild()

### Community 1798 - "Entity (Community 1798)"
Cohesion: 0.40
Nodes (5): RobotComponentTemplate.cs, OnBuild(), Perpetuum.Items.Templates, OnValidate(), Create()

### Community 1796 - "Entity (Community 1796)"
Cohesion: 0.70
Nodes (5): RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty.cs, RemoteCommandTranslatorArmorMaxProperty(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2043 - "Entity (Community 2043)"
Cohesion: 0.70
Nodes (5): ProductionGetCPRGFromLineQuery.cs, ProductionGetCPRGFromLineQuery.cs, Perpetuum.RequestHandlers.Production, ProductionGetCPRGFromLineQuery(), HandleRequest()

### Community 1934 - "Entity (Community 1934)"
Cohesion: 0.40
Nodes (5): IndustrialTarget.cs, CompareTo(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, return(), AddIndustrialValue()

### Community 2044 - "Entity (Community 2044)"
Cohesion: 0.70
Nodes (5): ProductionInsuranceList.cs, ProductionInsuranceList.cs, ProductionInsuranceList, HandleRequest(), Perpetuum.RequestHandlers.Production

### Community 1936 - "Entity (Community 1936)"
Cohesion: 0.70
Nodes (5): ISmartCreatureGroup.cs, ISmartCreatureGroup.cs, ISmartCreatureGroup, Perpetuum.Zones.NpcSystem.Flocks, AddDebugInfoToDictionary()

### Community 1935 - "Entity (Community 1935)"
Cohesion: 0.40
Nodes (5): RoamingFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, Update(), IsPresenceInSpawningState()

### Community 2042 - "Entity (Community 2042)"
Cohesion: 0.70
Nodes (5): ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots.cs, ZoneDisplayMissionSpots(), Perpetuum.RequestHandlers.Zone.MissionRequests, HandleRequest()

### Community 1933 - "Entity (Community 1933)"
Cohesion: 0.70
Nodes (5): IndustrialValue.cs, IndustrialValue.cs, IndustrialValue(), ToString(), Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement

### Community 2045 - "Entity (Community 2045)"
Cohesion: 0.70
Nodes (5): ProductionResearchQuery.cs, ProductionResearchQuery.cs, HandleRequest(), Perpetuum.RequestHandlers.Production, ProductionResearchQuery()

### Community 1668 - "Entity (Community 1668)"
Cohesion: 0.70
Nodes (5): ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed.cs, ZoneSetPlantSpeed, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 1666 - "Entity (Community 1666)"
Cohesion: 0.70
Nodes (5): CorporationBulletinDetails.cs, CorporationBulletinDetails.cs, Perpetuum.RequestHandlers.Corporations, CorporationBulletinDetails(), HandleRequest()

### Community 1667 - "Entity (Community 1667)"
Cohesion: 0.40
Nodes (5): MissionProcessorDeliverMission.cs, LookUpContainerForMissionDeliverItems(), foreach(), DeliverMissionByTargetList(), if()

### Community 1862 - "Entity (Community 1862)"
Cohesion: 0.40
Nodes (5): GiveExtensionPointsService.cs, InformAffectedCharacters(), GiveExtensionPointsToAccounts(), if(), foreach()

### Community 1860 - "Entity (Community 1860)"
Cohesion: 0.70
Nodes (5): InsurancePrice.cs, InsurancePrice.cs, Perpetuum.Services.Insurance, ToDictionary(), InsurancePrice

### Community 1861 - "Entity (Community 1861)"
Cohesion: 0.40
Nodes (5): HighScoreService.cs, if(), SendHighScoreToPlayer(), CreateHighScoreFromRecord(), HighScore()

### Community 1945 - "Entity (Community 1945)"
Cohesion: 0.40
Nodes (5): ISessionManager.cs, ISessionManager, Contains(), Get(), Perpetuum.Services.Sessions

### Community 1942 - "Entity (Community 1942)"
Cohesion: 0.40
Nodes (5): LockPacketBuilder.cs, BuildPacket(), VisitLock(), Perpetuum.Zones.Locking, VisitUnitLock()

### Community 1944 - "Entity (Community 1944)"
Cohesion: 0.70
Nodes (5): SocialServiceExtensions.cs, SocialServiceExtensions.cs, SendOnlineStateToFriends(), Perpetuum.Services.Social, FilterWhoBlockedMe()

### Community 1943 - "Entity (Community 1943)"
Cohesion: 0.40
Nodes (5): SparkRepository.cs, CreateSparkFromRecord(), Perpetuum.Services.Sparks, foreach(), Get()

### Community 1946 - "Entity (Community 1946)"
Cohesion: 0.70
Nodes (5): ProductionItemInfo.cs, ProductionItemInfo.cs, ProductionItemInfo(), ToDictionary(), Perpetuum.Services.ProductionEngine

### Community 1949 - "Entity (Community 1949)"
Cohesion: 0.40
Nodes (5): RobotInventory.cs, SendUpdateToOwner(), CheckParentRobotAndThrowIfFailed(), CheckParentRobot(), if()

### Community 1948 - "Entity (Community 1948)"
Cohesion: 0.70
Nodes (5): MissionEventInfo.cs, MissionEventInfo.cs, IsDefinitionMatching(), MissionEventInfo(), Perpetuum.Services.MissionEngine.MissionTargets

### Community 1947 - "Entity (Community 1947)"
Cohesion: 0.40
Nodes (5): ProductionFacilityEx.cs, if(), NotifyClient(), foreach(), SetPauseInFacility()

### Community 1619 - "Entity (Community 1619)"
Cohesion: 0.70
Nodes (5): TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels.cs, TeleportQueryWorldChannels, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 1620 - "Entity (Community 1620)"
Cohesion: 0.70
Nodes (5): EnumHelper.cs, EnumHelper.cs, Perpetuum, return(), for()

### Community 1583 - "Entity (Community 1583)"
Cohesion: 0.70
Nodes (5): RelayOpen.cs, RelayOpen.cs, HandleRequest(), Perpetuum.RequestHandlers, RelayOpen()

### Community 1584 - "Entity (Community 1584)"
Cohesion: 0.70
Nodes (5): ProductionForceEnd.cs, ProductionForceEnd.cs, ProductionForceEnd(), Perpetuum.RequestHandlers.Production, HandleRequest()

### Community 1665 - "Entity (Community 1665)"
Cohesion: 0.70
Nodes (5): CharacterSettingsSet.cs, CharacterSettingsSet.cs, Perpetuum.RequestHandlers.Characters, HandleRequest(), CharacterSettingsSet

### Community 1663 - "Entity (Community 1663)"
Cohesion: 0.70
Nodes (5): IntrusionsModule.cs, IntrusionsModule.cs, Perpetuum.Bootstrapper.Modules, IntrusionsModule, Load()

### Community 1664 - "Entity (Community 1664)"
Cohesion: 0.40
Nodes (5): CharacterSelect.cs, foreach(), HandleRequest(), GetJoinChannelData(), Perpetuum.RequestHandlers.Characters

### Community 1768 - "Entity (Community 1768)"
Cohesion: 0.70
Nodes (5): InfoProperty.cs, InfoProperty.cs, InfoProperty(), CalculateValue(), Perpetuum.Items

### Community 1769 - "Entity (Community 1769)"
Cohesion: 0.70
Nodes (5): PropertyModifierCollectionExtensions.cs, PropertyModifierCollectionExtensions.cs, Combine(), Perpetuum.Items.Extensions, PropertyModifierCollection()

### Community 1767 - "Entity (Community 1767)"
Cohesion: 0.70
Nodes (5): Paint.cs, Paint.cs, Activate(), Paint(), Perpetuum.Items

### Community 1982 - "Entity (Community 1982)"
Cohesion: 0.70
Nodes (5): SystemInfo.cs, SystemInfo.cs, HandleRequest(), SystemInfo, Perpetuum.RequestHandlers

### Community 1983 - "Entity (Community 1983)"
Cohesion: 0.70
Nodes (5): ServerMessage.cs, ServerMessage.cs, HandleRequest(), ServerMessage, Perpetuum.RequestHandlers

### Community 1984 - "Entity (Community 1984)"
Cohesion: 0.70
Nodes (5): GetIntrusionPublicLog.cs, GetIntrusionPublicLog.cs, Perpetuum.RequestHandlers.Intrusion, GetIntrusionPublicLog, HandleRequest()

### Community 1981 - "Entity (Community 1981)"
Cohesion: 0.70
Nodes (5): ConsoleLogger.cs, ConsoleLogger.cs, Perpetuum.Log.Loggers, Log(), ConsoleLogger()

### Community 1881 - "Entity (Community 1881)"
Cohesion: 0.40
Nodes (5): RelayStateService.cs, Perpetuum.Services.Relay, if(), SendStateToClient(), ConfigOnlyAllowAdmins()

### Community 1880 - "Entity (Community 1880)"
Cohesion: 0.40
Nodes (5): StreamExtensions.cs, if(), ArgumentOutOfRangeException(), catch(), TimeoutException()

### Community 1879 - "Entity (Community 1879)"
Cohesion: 0.70
Nodes (5): DeleteMineralNode.cs, DeleteMineralNode.cs, Perpetuum.Zones.Terrains.Materials.Minerals.Actions, DeleteMineralNode(), Execute()

### Community 1882 - "Entity (Community 1882)"
Cohesion: 0.70
Nodes (5): SessionManagerExtensions.cs, SessionManagerExtensions.cs, Perpetuum.Services.Sessions, HasFreeSlot(), DeselectCharacter()

### Community 1705 - "Entity (Community 1705)"
Cohesion: 0.40
Nodes (5): Container.Helpers.cs, GetFromStructure(), if(), GetWithItems(), ContainerHelper()

### Community 1707 - "Entity (Community 1707)"
Cohesion: 0.40
Nodes (5): ZoneDrawRamp.cs, foreach(), if(), for(), DrawRamp()

### Community 1706 - "Entity (Community 1706)"
Cohesion: 0.70
Nodes (5): AccountEpForActivityHistory.cs, AccountEpForActivityHistory.cs, AccountEpForActivityHistory(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2039 - "Entity (Community 2039)"
Cohesion: 0.70
Nodes (5): FieldStealthEffectGeneratorDeployer.cs, FieldStealthEffectGeneratorDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.FieldEffectGenerators, FieldStealthEffectGeneratorDeployer()

### Community 2037 - "Entity (Community 2037)"
Cohesion: 0.70
Nodes (5): TransportAssignmentContainerInfo.cs, TransportAssignmentContainerInfo.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentContainerInfo

### Community 2040 - "Entity (Community 2040)"
Cohesion: 0.70
Nodes (5): PbsGetLog.cs, PbsGetLog.cs, PBSGetLog, HandleRequest(), Perpetuum.RequestHandlers

### Community 2041 - "Entity (Community 2041)"
Cohesion: 0.70
Nodes (5): TransportAssignmentListContent.cs, TransportAssignmentListContent.cs, Perpetuum.RequestHandlers.TransportAssignments, HandleRequest(), TransportAssignmentListContent

### Community 2038 - "Entity (Community 2038)"
Cohesion: 0.40
Nodes (5): RobotExporter.cs, foreach(), AddRobotTemplateMergeAsync(), if(), AddChassisBonusAsync()

### Community 1778 - "Entity (Community 1778)"
Cohesion: 0.70
Nodes (5): TechTreeRequestHandler.cs, TechTreeRequestHandler.cs, HandleRequest(), Perpetuum.RequestHandlers.TechTree, SendInfoToCorporation()

### Community 1779 - "Entity (Community 1779)"
Cohesion: 0.40
Nodes (5): SteamListAccounts.cs, Perpetuum.RequestHandlers, PerpetuumException(), HandleRequest(), using()

### Community 1780 - "Entity (Community 1780)"
Cohesion: 0.40
Nodes (5): SparkUnlock.cs, using(), foreach(), HandleRequest(), Perpetuum.RequestHandlers.Sparks

### Community 1722 - "Entity (Community 1722)"
Cohesion: 0.40
Nodes (5): ItemSupply.cs, if(), foreach(), GetSuppliedItem(), ItemSupply()

### Community 1724 - "Entity (Community 1724)"
Cohesion: 0.70
Nodes (5): ServerInfoSet.cs, ServerInfoSet.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), ServerInfoSet()

### Community 1723 - "Entity (Community 1723)"
Cohesion: 0.40
Nodes (5): OneLocationTest.cs, TestOne(), for(), catch(), Perpetuum.Services.MissionEngine

### Community 1900 - "Entity (Community 1900)"
Cohesion: 0.40
Nodes (5): MiningLogHandler.cs, MiningLogHandler(), foreach(), WriteMiningLogToSql(), if()

### Community 1901 - "Entity (Community 1901)"
Cohesion: 0.70
Nodes (5): CombatLogHelper.cs, CombatLogHelper.cs, Perpetuum.Zones.CombatLogs, GetUnitInfo(), CombatLogHelper()

### Community 1902 - "Entity (Community 1902)"
Cohesion: 0.40
Nodes (5): NonPersistentArtifactGenerator.cs, GetNonPersistentArtifactIds(), Perpetuum.Zones.Artifacts.Generators, GenerateArtifacts(), foreach()

### Community 1849 - "Entity (Community 1849)"
Cohesion: 0.70
Nodes (5): ChannelJoin.cs, ChannelJoin.cs, HandleRequest(), ChannelJoin(), Perpetuum.RequestHandlers.Channels

### Community 1848 - "Entity (Community 1848)"
Cohesion: 0.40
Nodes (5): Hostile.cs, AddThreat(), Perpetuum.Zones.NpcSystem.ThreatManaging, CompareTo(), return()

### Community 1850 - "Entity (Community 1850)"
Cohesion: 0.40
Nodes (5): ArtifactLootGenerator.cs, GenerateLoot(), foreach(), Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2150 - "Entity (Community 2150)"
Cohesion: 0.83
Nodes (4): EquipmentSetBonusResult.cs, EquipmentSetBonusResult.cs, Perpetuum.Robots.EquipmentSets, EquipmentSetBonusResult()

### Community 2144 - "Entity (Community 2144)"
Cohesion: 0.83
Nodes (4): RobotChassis.cs, RobotChassis.cs, Perpetuum.Robots, RobotChassis()

### Community 2147 - "Entity (Community 2147)"
Cohesion: 0.50
Nodes (4): TradeItem.cs, TradeItem(), Visit(), AddItemTradeInfo()

### Community 2148 - "Entity (Community 2148)"
Cohesion: 0.83
Nodes (4): RandomFlockInfo.cs, RandomFlockInfo.cs, Perpetuum.Zones.NpcSystem.Presences, RandomFlockInfo

### Community 2146 - "Entity (Community 2146)"
Cohesion: 0.83
Nodes (4): PresenceFactory.cs, PresenceFactory.cs, Perpetuum.Zones.NpcSystem.Presences, PresenceFactory()

### Community 2145 - "Entity (Community 2145)"
Cohesion: 0.50
Nodes (4): Robot.Helpers.cs, if(), HybridRobotBuilder(), return()

### Community 2149 - "Entity (Community 2149)"
Cohesion: 0.50
Nodes (4): WeatherInfo.cs, ToString(), if(), WeatherInfo()

### Community 2107 - "Entity (Community 2107)"
Cohesion: 0.83
Nodes (4): DiscordPinnableMessage.cs, DiscordPinnableMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordPinnableMessage()

### Community 2104 - "Entity (Community 2104)"
Cohesion: 0.50
Nodes (4): Logger.cs, Warning(), Info(), Log()

### Community 2109 - "Entity (Community 2109)"
Cohesion: 0.50
Nodes (4): NewItemDialog.xaml.cs, if(), PickCalibrationAttribute_Click(), PickPrototypeAttribute_Click()

### Community 2105 - "Entity (Community 2105)"
Cohesion: 0.83
Nodes (4): EventMessage.cs, EventMessage.cs, Perpetuum.Services.EventServices.EventMessages, IEventMessage

### Community 2108 - "Entity (Community 2108)"
Cohesion: 0.83
Nodes (4): EconomyView.xaml.cs, EconomyView.xaml.cs, EconomyView(), Perpetuum.AdminTool.Views

### Community 2110 - "Entity (Community 2110)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView.xaml.cs, EconomyMoneySupplyView(), Perpetuum.AdminTool.Views

### Community 2106 - "Entity (Community 2106)"
Cohesion: 0.83
Nodes (4): EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView.xaml.cs, EconomySinkEffectivenessView(), Perpetuum.AdminTool.Views

### Community 2143 - "Entity (Community 2143)"
Cohesion: 0.50
Nodes (4): StandingExtensions.cs, SendStandingToDefaultCorps(), GetStandingServerEntityToPlayerHierarchy(), if()

### Community 2139 - "Entity (Community 2139)"
Cohesion: 0.50
Nodes (4): RelayStateService.cs, RelayStateService(), SendStateToAll(), CreateStateMessageBuilder()

### Community 2141 - "Entity (Community 2141)"
Cohesion: 0.50
Nodes (4): DreadnoughtModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, if()

### Community 2142 - "Entity (Community 2142)"
Cohesion: 0.50
Nodes (4): RobotTemplatesViewModel.cs, catch(), foreach(), if()

### Community 2140 - "Entity (Community 2140)"
Cohesion: 0.50
Nodes (4): CorePumpHandler.cs, foreach(), if(), CorePumpHandler()

### Community 2137 - "Entity (Community 2137)"
Cohesion: 0.83
Nodes (4): AutoMarketStatisticsView.xaml.cs, AutoMarketStatisticsView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketStatisticsView()

### Community 2138 - "Entity (Community 2138)"
Cohesion: 0.83
Nodes (4): AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel.cs, AddNpcLootRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2073 - "Entity (Community 2073)"
Cohesion: 0.83
Nodes (4): EntitySnapshot.cs, EntitySnapshot.cs, Perpetuum.AdminTool.Entities, EntitiesSnapshot

### Community 2074 - "Entity (Community 2074)"
Cohesion: 0.83
Nodes (4): ExtensionPickItem.cs, ExtensionPickItem.cs, Perpetuum.AdminTool.NewItem, ExtensionPickItem()

### Community 2078 - "Entity (Community 2078)"
Cohesion: 0.50
Nodes (4): DynamicProperty.cs, DynamicProperty(), ToString(), OnPropertyChanged()

### Community 2076 - "Entity (Community 2076)"
Cohesion: 0.50
Nodes (4): CombatStrategies.cs, TrySetPrimaryLock(), TargetMostHated(), if()

### Community 2075 - "Entity (Community 2075)"
Cohesion: 0.50
Nodes (4): CategoryFlagsNode.cs, for(), while(), if()

### Community 2072 - "Entity (Community 2072)"
Cohesion: 0.83
Nodes (4): ThreatExtensions.cs, ThreatExtensions.cs, Perpetuum.Zones.NpcSystem.ThreatManaging, GetMostHatedHostile()

### Community 2077 - "Entity (Community 2077)"
Cohesion: 0.50
Nodes (4): ReprocessSessionMember.cs, if(), ReprocessSessionMember(), foreach()

### Community 2214 - "Entity (Community 2214)"
Cohesion: 0.83
Nodes (4): DiscoveryResponseMessage.cs, DiscoveryResponseMessage.cs, DiscoveryResponseMessage(), Open.Nat.Upnp

### Community 2439 - "Entity (Community 2439)"
Cohesion: 0.50
Nodes (4): RiftsModule.cs, Load(), Perpetuum.Bootstrapper.Modules, RiftsModule

### Community 2210 - "Entity (Community 2210)"
Cohesion: 0.50
Nodes (4): MissionFilter.cs, foreach(), if(), MissionFilter()

### Community 2441 - "Entity (Community 2441)"
Cohesion: 0.50
Nodes (4): YellowPagesSearch.cs, YellowPagesSearch, HandleRequest(), Perpetuum.RequestHandlers.Corporations.YellowPages

### Community 2438 - "Entity (Community 2438)"
Cohesion: 0.50
Nodes (4): PBSGetNetwork.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSGetNetwork, HandleRequest()

### Community 2211 - "Entity (Community 2211)"
Cohesion: 0.50
Nodes (4): GameTimeService.cs, SendDayTimeNotification(), RefreshCurrentDayTime(), GameTimeService()

### Community 2447 - "Entity (Community 2447)"
Cohesion: 0.50
Nodes (4): CorporationSetInfo.cs, Perpetuum.RequestHandlers.Corporations, CorporationSetInfo, HandleRequest()

### Community 2212 - "Entity (Community 2212)"
Cohesion: 0.83
Nodes (4): EconomyPriceIndexRow.cs, EconomyPriceIndexRow.cs, Perpetuum.AdminTool.Economy, EconomyPriceIndexRow

### Community 2437 - "Entity (Community 2437)"
Cohesion: 0.83
Nodes (4): AggregateFieldPickItem.cs, AggregateFieldPickItem.cs, Perpetuum.AdminTool.EquipmentSets, AggregateFieldPickItem

### Community 2442 - "Entity (Community 2442)"
Cohesion: 0.50
Nodes (4): ExtensionBuyForPoints.cs, Perpetuum.RequestHandlers.Extensions, using(), HandleRequest()

### Community 2444 - "Entity (Community 2444)"
Cohesion: 0.83
Nodes (4): InsuranceConfigRow.cs, InsuranceConfigRow.cs, OnParamValueChanged(), Perpetuum.AdminTool.Economy

### Community 2213 - "Entity (Community 2213)"
Cohesion: 0.50
Nodes (4): MissionPayOutLog.cs, SaveToDb(), SaveLog(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2207 - "Entity (Community 2207)"
Cohesion: 0.83
Nodes (4): EconomyNicFlowRow.cs, EconomyNicFlowRow.cs, Perpetuum.AdminTool.Economy, EconomyNicFlowRow

### Community 2209 - "Entity (Community 2209)"
Cohesion: 0.83
Nodes (4): HighScoreExtensions.cs, HighScoreExtensions.cs, Perpetuum.Services.HighScores, UpdateHighScoreAsync()

### Community 2440 - "Entity (Community 2440)"
Cohesion: 0.50
Nodes (4): CorporationRemoveMember.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2208 - "Entity (Community 2208)"
Cohesion: 0.50
Nodes (4): ScorcherModule.cs, ScorcherModule(), GetAffectedTargetsRecursively(), if()

### Community 2443 - "Entity (Community 2443)"
Cohesion: 0.50
Nodes (4): ActiveAI.cs, if(), foreach(), ActiveAI()

### Community 2446 - "Entity (Community 2446)"
Cohesion: 0.50
Nodes (4): GuardCombatDroneAI.cs, ToAttackCombatDroneAI(), GuardCombatDroneAI(), if()

### Community 2445 - "Entity (Community 2445)"
Cohesion: 0.83
Nodes (4): MaterialPickItem.cs, MaterialPickItem.cs, Perpetuum.AdminTool.Seasons, MaterialPickItem()

### Community 2268 - "Entity (Community 2268)"
Cohesion: 0.50
Nodes (4): UnitExtensions.cs, foreach(), return(), if()

### Community 2261 - "Entity (Community 2261)"
Cohesion: 0.50
Nodes (4): CellCoord.cs, Equals(), if(), CellCoord()

### Community 2266 - "Entity (Community 2266)"
Cohesion: 0.50
Nodes (4): CustomDictionary.cs, if(), CustomDictionary(), foreach()

### Community 2263 - "Entity (Community 2263)"
Cohesion: 0.50
Nodes (4): ArtifactScannerFactory.cs, if(), CreateArtifactScanner(), Perpetuum.Zones.Artifacts.Scanners

### Community 2267 - "Entity (Community 2267)"
Cohesion: 0.83
Nodes (4): DirectMessage.cs, DirectMessage.cs, Perpetuum.Services.EventServices.EventMessages, DirectMessage()

### Community 2265 - "Entity (Community 2265)"
Cohesion: 0.50
Nodes (4): PropertyModifierCollection.cs, GetPropertyModifier(), Perpetuum.Items, TryGetPropertyModifier()

### Community 2264 - "Entity (Community 2264)"
Cohesion: 0.50
Nodes (4): LockValidator.cs, Perpetuum.Zones.Locking, VisitTerrainLock(), VisitUnitLock()

### Community 2262 - "Entity (Community 2262)"
Cohesion: 0.83
Nodes (4): MissionContainer.cs, MissionContainer.cs, Perpetuum.Services.Looting, MissionContainer()

### Community 2253 - "Entity (Community 2253)"
Cohesion: 0.50
Nodes (4): LockPacketBuilder.cs, VisitTerrainLock(), LockPacketBuilder(), AppendTo()

### Community 2257 - "Entity (Community 2257)"
Cohesion: 0.50
Nodes (4): MineralScanResultBuilder.cs, MineralScanResultBuilder(), for(), if()

### Community 2256 - "Entity (Community 2256)"
Cohesion: 0.50
Nodes (4): ItemShopEntry.cs, PerpetuumException(), ItemShopEntry(), if()

### Community 2255 - "Entity (Community 2255)"
Cohesion: 0.50
Nodes (4): LineOfSight.cs, OnDebugLOS(), if(), IsInLineOfSight()

### Community 2259 - "Entity (Community 2259)"
Cohesion: 0.83
Nodes (4): MarketInfoService.cs, MarketInfoService.cs, MarketInfoService(), Perpetuum.Services.MarketEngine

### Community 2254 - "Entity (Community 2254)"
Cohesion: 0.50
Nodes (4): QuadTree.cs, QuadTree(), Add(), if()

### Community 2258 - "Entity (Community 2258)"
Cohesion: 0.50
Nodes (4): LandMineDeployer.cs, CanDeploy(), CreateDeployableItem(), Perpetuum.Zones.LandMines

### Community 2260 - "Entity (Community 2260)"
Cohesion: 0.83
Nodes (4): LootGeneratorItemInfo.cs, LootGeneratorItemInfo.cs, Perpetuum.Services.Looting, LootGeneratorItemInfo()

### Community 2223 - "Entity (Community 2223)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Container.cs, if(), ContainerFinder(), Visit()

### Community 2222 - "Entity (Community 2222)"
Cohesion: 0.83
Nodes (4): AutoMarketRawMaterialRow.cs, AutoMarketRawMaterialRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketRawMaterialRow

### Community 2227 - "Entity (Community 2227)"
Cohesion: 0.83
Nodes (4): TemplatePickItem.cs, TemplatePickItem.cs, Perpetuum.AdminTool.Common, TemplatePickItem

### Community 2224 - "Entity (Community 2224)"
Cohesion: 0.83
Nodes (4): EntityPickItem.cs, EntityPickItem.cs, Perpetuum.AdminTool.Common, EntityPickItem

### Community 2226 - "Entity (Community 2226)"
Cohesion: 0.83
Nodes (4): DynamicCalibrationTemplate.cs, DynamicCalibrationTemplate.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, DynamicCalibrationTemplate()

### Community 2225 - "Entity (Community 2225)"
Cohesion: 0.50
Nodes (4): DynamicCalibrationProgram.cs, DynamicCalibrationProgram(), if(), ToDictionary()

### Community 2229 - "Entity (Community 2229)"
Cohesion: 0.83
Nodes (4): EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets.cs, EconomyListingAgeBuckets, Perpetuum.AdminTool.Economy

### Community 2228 - "Entity (Community 2228)"
Cohesion: 0.50
Nodes (4): PBSReactor.cs, AddReactorInfo(), if(), PBSReactor()

### Community 2194 - "Entity (Community 2194)"
Cohesion: 0.50
Nodes (4): ZoneMissionInProgress.cs, if(), switch(), ZoneMissionInProgress()

### Community 2193 - "Entity (Community 2193)"
Cohesion: 0.50
Nodes (4): MissionStructureHelpers.cs, Perpetuum.Services.MissionEngine.MissionStructures, MissionStructureNameGenerator, Generate()

### Community 2192 - "Entity (Community 2192)"
Cohesion: 0.83
Nodes (4): ArtifactLootItems.cs, ArtifactLootItems.cs, Perpetuum.Zones.Artifacts.Generators.Loot, ArtifactLootItems()

### Community 2198 - "Entity (Community 2198)"
Cohesion: 0.50
Nodes (4): ZoneEffect.cs, if(), GetHashCode(), Perpetuum.Zones.Effects.ZoneEffects

### Community 2195 - "Entity (Community 2195)"
Cohesion: 0.50
Nodes (4): RandomMission.cs, CheckForBrokenLinks(), RandomMission(), if()

### Community 2197 - "Entity (Community 2197)"
Cohesion: 0.50
Nodes (4): ChannelMessageHandler.cs, SendWelcomeMessageExitTutorial(), SendNewPlayerTutorialMessage(), Perpetuum.Services.Channels

### Community 2196 - "Entity (Community 2196)"
Cohesion: 0.83
Nodes (4): IBlobEmitter.cs, IBlobEmitter.cs, Perpetuum.Zones.Blobs.BlobEmitters, IBlobEmitter

### Community 2199 - "Entity (Community 2199)"
Cohesion: 0.50
Nodes (4): ChannelManagerExtensions.cs, GetChannelMemberRoleByCorporationRole(), CreateAndJoinChannel(), Perpetuum.Services.Channels

### Community 2326 - "Entity (Community 2326)"
Cohesion: 0.50
Nodes (4): SeasonObjectiveRow.cs, if(), RefreshAvailableMaterials(), OnPropertyChanged()

### Community 2322 - "Entity (Community 2322)"
Cohesion: 0.83
Nodes (4): EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow.cs, EconomyCorporationWealthRow, Perpetuum.AdminTool.Economy

### Community 2321 - "Entity (Community 2321)"
Cohesion: 0.50
Nodes (4): GenxyString.cs, GenxyString(), Equals(), if()

### Community 2325 - "Entity (Community 2325)"
Cohesion: 0.50
Nodes (4): CorporationData.cs, Select(), if(), CorporationData()

### Community 2320 - "Entity (Community 2320)"
Cohesion: 0.83
Nodes (4): AddLanguageViewModel.cs, AddLanguageViewModel.cs, AddLanguageViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2323 - "Entity (Community 2323)"
Cohesion: 0.50
Nodes (4): EntityIDGenerator.cs, Perpetuum.EntityFramework, RandomIDGenerator, Fix()

### Community 2324 - "Entity (Community 2324)"
Cohesion: 0.83
Nodes (4): DeviceEventArgs.cs, DeviceEventArgs.cs, DeviceEventArgs(), Open.Nat.EventArgs

### Community 2319 - "Entity (Community 2319)"
Cohesion: 0.83
Nodes (4): GlobalConfiguration.cs, GlobalConfiguration.cs, GlobalConfiguration, Perpetuum

### Community 2318 - "Entity (Community 2318)"
Cohesion: 0.83
Nodes (4): EntityAggregateServices.cs, EntityAggregateServices.cs, Perpetuum.Bootstrapper, EntityAggregateServices

### Community 2317 - "Entity (Community 2317)"
Cohesion: 0.50
Nodes (4): EntityDynamicProperties.cs, if(), OnUpdated(), GetOrAdd()

### Community 2164 - "Entity (Community 2164)"
Cohesion: 0.50
Nodes (4): EntityComparer.cs, Equals(), Perpetuum.Comparers, GetHashCode()

### Community 2159 - "Entity (Community 2159)"
Cohesion: 0.50
Nodes (4): SelfDestructModule.cs, OnAction(), AcceptVisitor(), Perpetuum.Modules

### Community 2162 - "Entity (Community 2162)"
Cohesion: 0.50
Nodes (4): CoreRecharger.cs, Perpetuum.Units, CoreRecharger, NullCoreRecharger

### Community 2163 - "Entity (Community 2163)"
Cohesion: 0.50
Nodes (4): ModuleProperty.cs, ApplyEffectModifiers(), if(), ModuleProperty()

### Community 2160 - "Entity (Community 2160)"
Cohesion: 0.50
Nodes (4): MiningAmountModifierProperty.cs, if(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2161 - "Entity (Community 2161)"
Cohesion: 0.50
Nodes (4): TimeSpanExtensions.cs, ToHumanTimeString(), if(), Multiply()

### Community 2158 - "Entity (Community 2158)"
Cohesion: 0.83
Nodes (4): MissionProcessorAbortMission.cs, MissionProcessorAbortMission.cs, AbortMissionByRequest(), Perpetuum.Services.MissionEngine.MissionProcessorObjects

### Community 2157 - "Entity (Community 2157)"
Cohesion: 0.50
Nodes (4): ShiftedConsumerTimer.cs, ShiftedConsumerTimer(), action(), IsPassed()

### Community 2365 - "Entity (Community 2365)"
Cohesion: 0.50
Nodes (4): TranslationStore.cs, foreach(), TranslationStore(), if()

### Community 2369 - "Entity (Community 2369)"
Cohesion: 0.50
Nodes (4): ZoneCreateTeleportColumn.cs, Perpetuum.RequestHandlers.Zone, HandleRequest(), ZoneCreateTeleportColumn

### Community 2368 - "Entity (Community 2368)"
Cohesion: 0.83
Nodes (4): EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView.xaml.cs, EconomyMarketHealthView(), Perpetuum.AdminTool.Views

### Community 2371 - "Entity (Community 2371)"
Cohesion: 0.83
Nodes (4): ZoneEnterInfo.cs, ZoneEnterInfo.cs, Perpetuum.Zones, ZoneEnterInfo()

### Community 2366 - "Entity (Community 2366)"
Cohesion: 0.50
Nodes (4): Unit.Visibility.cs, if(), UpdateUnitVisibility(), OnUnitVisibilityUpdated()

### Community 2363 - "Entity (Community 2363)"
Cohesion: 0.50
Nodes (4): MarketAvailableItems.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, foreach()

### Community 2367 - "Entity (Community 2367)"
Cohesion: 0.50
Nodes (4): SparkRemove.cs, Perpetuum.RequestHandlers.Sparks, HandleRequest(), using()

### Community 2364 - "Entity (Community 2364)"
Cohesion: 0.50
Nodes (4): SteamListAccounts.cs, CreateNewSteamAccount(), SteamListAccounts(), if()

### Community 2370 - "Entity (Community 2370)"
Cohesion: 0.50
Nodes (4): CharacterCreate.cs, PerpetuumException(), CharacterCreate(), if()

### Community 2372 - "Entity (Community 2372)"
Cohesion: 0.50
Nodes (4): ExtensionRemoveLevel.cs, foreach(), ExtensionRemoveLevel(), if()

### Community 2428 - "Entity (Community 2428)"
Cohesion: 0.50
Nodes (4): TeleportGetChannelList.cs, HandleRequest(), Perpetuum.RequestHandlers, PerpetuumException()

### Community 2431 - "Entity (Community 2431)"
Cohesion: 0.83
Nodes (4): NatDeviceNotFoundException.cs, NatDeviceNotFoundException.cs, Open.Nat.Exceptions, NatDeviceNotFoundException()

### Community 2430 - "Entity (Community 2430)"
Cohesion: 0.83
Nodes (4): StrongHoldZone.cs, StrongHoldZone.cs, StrongHoldZone(), Perpetuum.Zones

### Community 2434 - "Entity (Community 2434)"
Cohesion: 0.50
Nodes (4): GetItemSummary.cs, Perpetuum.RequestHandlers, GetItemSummary, HandleRequest()

### Community 2432 - "Entity (Community 2432)"
Cohesion: 0.50
Nodes (4): ItemInfo.cs, ItemInfo(), Equals(), if()

### Community 2426 - "Entity (Community 2426)"
Cohesion: 0.50
Nodes (4): RobotSqlBuilder.cs, if(), foreach(), AppendPartStats()

### Community 2427 - "Entity (Community 2427)"
Cohesion: 0.83
Nodes (4): CorporationLogEvent.cs, CorporationLogEvent.cs, CorporationLogEvent, Perpetuum.Groups.Corporations.Loggers

### Community 2429 - "Entity (Community 2429)"
Cohesion: 0.50
Nodes (4): MarketCreateSellOrder.cs, HandleRequest(), Perpetuum.RequestHandlers.Markets, using()

### Community 2435 - "Entity (Community 2435)"
Cohesion: 0.83
Nodes (4): RobotLeg.cs, RobotLeg.cs, Perpetuum.Robots, RobotLeg()

### Community 2433 - "Entity (Community 2433)"
Cohesion: 0.50
Nodes (4): SeasonTierRow.cs, OnSelectedPackageChanged(), Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged()

### Community 2436 - "Entity (Community 2436)"
Cohesion: 0.50
Nodes (4): WaypointMovement.cs, Update(), Start(), Perpetuum.Zones.Movements

### Community 2252 - "Entity (Community 2252)"
Cohesion: 0.50
Nodes (4): Lock.cs, if(), Equals(), OnChanged()

### Community 2248 - "Entity (Community 2248)"
Cohesion: 0.50
Nodes (4): TransactionExtensions.cs, OnCompleted(), action(), EnlistVolatile()

### Community 2251 - "Entity (Community 2251)"
Cohesion: 0.50
Nodes (4): Coin.cs, CreateICSCoin(), Coin(), CreateUniversalCoin()

### Community 2245 - "Entity (Community 2245)"
Cohesion: 0.50
Nodes (4): EscortIndustrialDroneAI.cs, WriteLog(), EscortIndustrialDroneAI(), if()

### Community 2246 - "Entity (Community 2246)"
Cohesion: 0.50
Nodes (4): WeightedCollection.cs, Clear(), while(), if()

### Community 2247 - "Entity (Community 2247)"
Cohesion: 0.83
Nodes (4): PvpZone.cs, PvpZone.cs, Perpetuum.Zones, PvpZone()

### Community 2250 - "Entity (Community 2250)"
Cohesion: 0.83
Nodes (4): DateTimeExtensions.cs, DateTimeExtensions.cs, Perpetuum, ToRange()

### Community 2249 - "Entity (Community 2249)"
Cohesion: 0.83
Nodes (4): LookupExtensions.cs, LookupExtensions.cs, Perpetuum, if()

### Community 2117 - "Entity (Community 2117)"
Cohesion: 0.83
Nodes (4): RobotTemplatePanelViewModel.cs, RobotTemplatePanelViewModel.cs, OnNameChanged(), Perpetuum.AdminTool.NewRobot

### Community 2113 - "Entity (Community 2113)"
Cohesion: 0.50
Nodes (4): BufferedLogger.cs, Flush(), OnFlushing(), if()

### Community 2112 - "Entity (Community 2112)"
Cohesion: 0.83
Nodes (4): IFlockConfiguration.cs, IFlockConfiguration.cs, IFlockConfiguration, Perpetuum.Zones.NpcSystem.Flocks

### Community 2116 - "Entity (Community 2116)"
Cohesion: 0.83
Nodes (4): TechTreeGroupPickItem.cs, TechTreeGroupPickItem.cs, Perpetuum.AdminTool.NewItem, TechTreeGroupPickItem()

### Community 2114 - "Entity (Community 2114)"
Cohesion: 0.50
Nodes (4): RoamingState.cs, if(), foreach(), RoamingState()

### Community 2111 - "Entity (Community 2111)"
Cohesion: 0.50
Nodes (4): EntityDetailView.xaml.cs, OnRemoveStatClick(), if(), OnPickAttributeClick()

### Community 2115 - "Entity (Community 2115)"
Cohesion: 0.83
Nodes (4): ICharacterTransactionLogger.cs, ICharacterTransactionLogger.cs, Perpetuum.Accounting.Characters, ICharacterTransactionLogger

### Community 2166 - "Entity (Community 2166)"
Cohesion: 0.50
Nodes (4): ConstructionModule.cs, CreateBeam(), DoConstruct(), ConstructionModule()

### Community 2165 - "Entity (Community 2165)"
Cohesion: 0.83
Nodes (4): ExpiringLosHolder.cs, ExpiringLosHolder.cs, ExpiringLosHolder(), Perpetuum.Units

### Community 2171 - "Entity (Community 2171)"
Cohesion: 0.50
Nodes (4): MineralLayerVisitor.cs, VisitOreLayer(), VisitMineralLayer(), VisitLayer()

### Community 2167 - "Entity (Community 2167)"
Cohesion: 0.83
Nodes (4): ZoneExtensions.Npc.cs, ZoneExtensions.Npc.cs, AddDynamicPresenceToPosition(), Perpetuum.Zones

### Community 2169 - "Entity (Community 2169)"
Cohesion: 0.83
Nodes (4): IOptionalProperty.cs, IOptionalProperty.cs, Perpetuum.Units, IOptionalProperty

### Community 2168 - "Entity (Community 2168)"
Cohesion: 0.83
Nodes (4): INotifyOptionalPropertyChanged.cs, INotifyOptionalPropertyChanged.cs, Perpetuum.Units, INotifyOptionalPropertyChanged

### Community 2170 - "Entity (Community 2170)"
Cohesion: 0.83
Nodes (4): RobotHead.cs, RobotHead.cs, RobotHead(), Perpetuum.Robots

### Community 2271 - "Entity (Community 2271)"
Cohesion: 0.50
Nodes (4): NewRobotDialog.xaml.cs, if(), PickAttributeLeg_Click(), PickAttributeInventory_Click()

### Community 2270 - "Entity (Community 2270)"
Cohesion: 0.50
Nodes (4): IntRange.cs, Equals(), ToString(), IntRange()

### Community 2276 - "Entity (Community 2276)"
Cohesion: 0.83
Nodes (4): TeleportStrategyFactories.cs, TeleportStrategyFactories.cs, Perpetuum.Bootstrapper, TeleportStrategyFactories

### Community 2272 - "Entity (Community 2272)"
Cohesion: 0.50
Nodes (4): EntityEnvironment.cs, WriteEnvironmentToSql(), if(), ConvertFromString()

### Community 2273 - "Entity (Community 2273)"
Cohesion: 0.83
Nodes (4): MtProduct.cs, MtProduct.cs, Perpetuum.Accounting, MtProduct

### Community 2269 - "Entity (Community 2269)"
Cohesion: 0.50
Nodes (4): RandomWalkableAroundPositionFinder.cs, RandomWalkableAroundPositionFinder(), for(), if()

### Community 2274 - "Entity (Community 2274)"
Cohesion: 0.50
Nodes (4): MtProductHelper.cs, GetByAccountTransactionType(), Perpetuum.Accounting, GetProductInfos()

### Community 2275 - "Entity (Community 2275)"
Cohesion: 0.83
Nodes (4): InsurancePriceRow.cs, InsurancePriceRow.cs, Perpetuum.AdminTool.Economy, InsurancePriceRow

### Community 2404 - "Entity (Community 2404)"
Cohesion: 0.83
Nodes (4): EconomyViewModel.cs, EconomyViewModel.cs, Perpetuum.AdminTool.ViewModels, EconomyViewModel()

### Community 2396 - "Entity (Community 2396)"
Cohesion: 0.50
Nodes (4): CorporationHandler.cs, CorporationHandler(), if(), ArgumentOutOfRangeException()

### Community 2399 - "Entity (Community 2399)"
Cohesion: 0.83
Nodes (4): RandomMissionItem.cs, RandomMissionItem.cs, RandomMissionItem, Perpetuum.Services.MissionEngine

### Community 2398 - "Entity (Community 2398)"
Cohesion: 0.83
Nodes (4): AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView.xaml.cs, AutoMarketOrdersView(), Perpetuum.AdminTool.Views

### Community 2403 - "Entity (Community 2403)"
Cohesion: 0.50
Nodes (4): TimedProcess.cs, Update(), TimedProcess(), ProcessDecorator()

### Community 2394 - "Entity (Community 2394)"
Cohesion: 0.83
Nodes (4): Kernel.cs, Kernel.cs, Kernel, Perpetuum.Services.TechTree

### Community 2395 - "Entity (Community 2395)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigView.xaml.cs, AutoMarketConfigView.xaml.cs, Perpetuum.AdminTool.Views, AutoMarketConfigView()

### Community 2397 - "Entity (Community 2397)"
Cohesion: 0.50
Nodes (4): AccountUpdate.cs, Perpetuum.RequestHandlers.AdminTools, HandleRequest(), PerpetuumException()

### Community 2400 - "Entity (Community 2400)"
Cohesion: 0.50
Nodes (4): TechTreeNode.cs, if(), TechTreeNode(), Equals()

### Community 2402 - "Entity (Community 2402)"
Cohesion: 0.50
Nodes (4): CorporationDonate.cs, using(), Perpetuum.RequestHandlers.Corporations, HandleRequest()

### Community 2401 - "Entity (Community 2401)"
Cohesion: 0.83
Nodes (4): ILogEvent.cs, ILogEvent.cs, Perpetuum.Log, ILogEvent

### Community 2393 - "Entity (Community 2393)"
Cohesion: 0.50
Nodes (4): CharacterSelect.cs, PerpetuumException(), CharacterSelect(), if()

### Community 2356 - "Entity (Community 2356)"
Cohesion: 0.83
Nodes (4): EconomySinkRow.cs, EconomySinkRow.cs, EconomySinkRow, Perpetuum.AdminTool.Economy

### Community 2359 - "Entity (Community 2359)"
Cohesion: 0.83
Nodes (4): EconomyMoneySupplyData.cs, EconomyMoneySupplyData.cs, Perpetuum.AdminTool.Economy, EconomyMoneySupplyData

### Community 2355 - "Entity (Community 2355)"
Cohesion: 0.50
Nodes (4): GangUpdatePacketBuilder.cs, foreach(), Build(), Perpetuum.Groups.Gangs

### Community 2362 - "Entity (Community 2362)"
Cohesion: 0.83
Nodes (4): PointTypePickItem.cs, PointTypePickItem.cs, PointTypePickItem(), Perpetuum.AdminTool.NewItem

### Community 2360 - "Entity (Community 2360)"
Cohesion: 0.83
Nodes (4): SparkTeleportDevice.cs, SparkTeleportDevice.cs, Perpetuum.Items, SparkTeleportDevice

### Community 2358 - "Entity (Community 2358)"
Cohesion: 0.50
Nodes (4): StationaryIdleAI.cs, if(), StationaryIdleAI(), ToAggressorAI()

### Community 2357 - "Entity (Community 2357)"
Cohesion: 0.83
Nodes (4): SetMemberPickItem.cs, SetMemberPickItem.cs, Perpetuum.AdminTool.EquipmentSets, SetMemberPickItem

### Community 2354 - "Entity (Community 2354)"
Cohesion: 0.50
Nodes (4): GZip.cs, Decompress(), fixed(), Perpetuum

### Community 2361 - "Entity (Community 2361)"
Cohesion: 0.50
Nodes (4): MainViewModel.cs, catch(), UpdateStatus(), if()

### Community 2185 - "Entity (Community 2185)"
Cohesion: 0.50
Nodes (4): CharacterSocial.cs, if(), LoadFromDb(), CharacterSocial()

### Community 2180 - "Entity (Community 2180)"
Cohesion: 0.83
Nodes (4): PositionFinderExtensions.cs, PositionFinderExtensions.cs, FindOrThrow(), Perpetuum.Zones.Finders

### Community 2181 - "Entity (Community 2181)"
Cohesion: 0.50
Nodes (4): ClosestWalkablePositionFinder.cs, while(), Perpetuum.Zones.Finders.PositionFinders, Find()

### Community 2182 - "Entity (Community 2182)"
Cohesion: 0.50
Nodes (4): SparkRepository.cs, GetAll(), SparkRepository(), if()

### Community 2184 - "Entity (Community 2184)"
Cohesion: 0.83
Nodes (4): IWallet.cs, IWallet.cs, Perpetuum.Wallets, IWallet

### Community 2179 - "Entity (Community 2179)"
Cohesion: 0.83
Nodes (4): CorporationConfiguration.cs, CorporationConfiguration.cs, CorporationConfiguration, Perpetuum

### Community 2183 - "Entity (Community 2183)"
Cohesion: 0.50
Nodes (4): ProductionComponentCollector.cs, Visit(), ProductionComponentCollector(), CollectProductionComponents()

### Community 2178 - "Entity (Community 2178)"
Cohesion: 0.83
Nodes (4): CalibrationDefault.cs, CalibrationDefault.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms, CalibrationDefault()

### Community 2206 - "Entity (Community 2206)"
Cohesion: 0.50
Nodes (4): AdaptiveAlloyModule.cs, InterlockedAddWithOverflowCheck(), if(), ItemPropertyModifier()

### Community 2201 - "Entity (Community 2201)"
Cohesion: 0.50
Nodes (4): PBSEffectEmitter.cs, if(), OnEffectRemoved(), GetTargetsByPosition()

### Community 2204 - "Entity (Community 2204)"
Cohesion: 0.50
Nodes (4): UnitScannerModule.cs, Visit(), AddScannedItem(), UnitScanner()

### Community 2200 - "Entity (Community 2200)"
Cohesion: 0.83
Nodes (4): Rsa.cs, Rsa.cs, if(), Perpetuum

### Community 2203 - "Entity (Community 2203)"
Cohesion: 0.83
Nodes (4): ReadOnlyOptionalProperty.cs, ReadOnlyOptionalProperty.cs, Perpetuum.Units, ReadOnlyOptionalProperty()

### Community 2202 - "Entity (Community 2202)"
Cohesion: 0.50
Nodes (4): Transactional.cs, Enlist(), InDoubt(), if()

### Community 2205 - "Entity (Community 2205)"
Cohesion: 0.50
Nodes (4): ConnectionActivity.cs, while(), if(), SilentFor()

### Community 2418 - "Entity (Community 2418)"
Cohesion: 0.50
Nodes (4): MobileStrongholdTeleport.cs, if(), CheckDeploymentAndThrow(), MobileStrongholdTeleport()

### Community 2424 - "Entity (Community 2424)"
Cohesion: 0.83
Nodes (4): TrainingZone.cs, TrainingZone.cs, Perpetuum.Zones, TrainingZone()

### Community 2420 - "Entity (Community 2420)"
Cohesion: 0.50
Nodes (4): PlayerMovement.cs, while(), Update(), Perpetuum.Players

### Community 2419 - "Entity (Community 2419)"
Cohesion: 0.50
Nodes (4): Chat.cs, GetChatLogger(), _chatLoggerFactory(), Chat()

### Community 2423 - "Entity (Community 2423)"
Cohesion: 0.50
Nodes (4): SetStanding.cs, Perpetuum.RequestHandlers.Standings, HandleRequest(), using()

### Community 2425 - "Entity (Community 2425)"
Cohesion: 0.50
Nodes (4): SparkChange.cs, using(), Perpetuum.RequestHandlers.Sparks, HandleRequest()

### Community 2417 - "Entity (Community 2417)"
Cohesion: 0.83
Nodes (4): IVolunteerCEORepository.cs, IVolunteerCEORepository.cs, IVolunteerCEORepository, Perpetuum.Groups.Corporations

### Community 2416 - "Entity (Community 2416)"
Cohesion: 0.50
Nodes (4): GetRobotInfo.cs, if(), GetRobotInfo(), PerpetuumException()

### Community 2421 - "Entity (Community 2421)"
Cohesion: 0.50
Nodes (4): MineralNodeGeneratorFactory.cs, NullGenerator, RandomWalkMineralNodeGenerator(), Perpetuum.Zones.Terrains.Materials.Minerals.Generators

### Community 2422 - "Entity (Community 2422)"
Cohesion: 0.50
Nodes (4): MobileWorldTeleport.cs, if(), MobileWorldTeleport(), CheckDeploymentAndThrow()

### Community 2415 - "Entity (Community 2415)"
Cohesion: 0.50
Nodes (4): ExtensionResetCharacter.cs, PerpetuumException(), if(), ExtensionResetCharacter()

### Community 2130 - "Entity (Community 2130)"
Cohesion: 0.50
Nodes (4): PackageItemPickItem.cs, if(), foreach(), PackageItemPickItem()

### Community 2125 - "Entity (Community 2125)"
Cohesion: 0.50
Nodes (4): EconomyMoneySupplyViewModel.cs, foreach(), catch(), OnIsLoadingChanged()

### Community 2129 - "Entity (Community 2129)"
Cohesion: 0.50
Nodes (4): EnvironmentalEffectHandler.cs, EnvironmentalEffectHandler(), OnStateChange(), if()

### Community 2124 - "Entity (Community 2124)"
Cohesion: 0.50
Nodes (4): StaticExpiringFlock.cs, Perpetuum.Zones.NpcSystem.Presences.RandomExpiringPresence, IsPresenceInSpawningState(), GetSpawnPosition()

### Community 2126 - "Entity (Community 2126)"
Cohesion: 0.83
Nodes (4): IRandomStaticPresence.cs, IRandomStaticPresence.cs, IRandomStaticPresence, Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2127 - "Entity (Community 2127)"
Cohesion: 0.50
Nodes (4): FlockRepository.cs, while(), LoadPresencePicksAsync(), FlockRepository()

### Community 2128 - "Entity (Community 2128)"
Cohesion: 0.50
Nodes (4): StrongholdRiftManager.cs, StrongholdRiftManager(), SpawnRift(), SpawnAll()

### Community 2098 - "Entity (Community 2098)"
Cohesion: 0.50
Nodes (4): SensorJammerModule.cs, SensorJammerModule(), SensorJammerEventArgs(), if()

### Community 2097 - "Entity (Community 2097)"
Cohesion: 0.83
Nodes (4): MiningIndustrialTurretAI.cs, MiningIndustrialTurretAI.cs, Perpetuum.Zones.NpcSystem.AI, MiningIndustrialTurretAI()

### Community 2093 - "Entity (Community 2093)"
Cohesion: 0.83
Nodes (4): SapAttackersSpawnMessage.cs, SapAttackersSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, SapAttackersSpawnMessage()

### Community 2091 - "Entity (Community 2091)"
Cohesion: 0.83
Nodes (4): SapStateMessage.cs, SapStateMessage.cs, SapStateMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2092 - "Entity (Community 2092)"
Cohesion: 0.83
Nodes (4): AggressiveBehavior.cs, AggressiveBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, AggressiveBehavior()

### Community 2096 - "Entity (Community 2096)"
Cohesion: 0.83
Nodes (4): NpcReinforcementsMessage.cs, NpcReinforcementsMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcReinforcementsMessage()

### Community 2094 - "Entity (Community 2094)"
Cohesion: 0.83
Nodes (4): OreNpcSpawnMessage.cs, OreNpcSpawnMessage.cs, Perpetuum.Services.EventServices.EventMessages, OreNpcSpawnMessage()

### Community 2095 - "Entity (Community 2095)"
Cohesion: 0.83
Nodes (4): NpcStateMessage.cs, NpcStateMessage.cs, Perpetuum.Services.EventServices.EventMessages, NpcStateMessage()

### Community 2277 - "Entity (Community 2277)"
Cohesion: 0.50
Nodes (4): RobotTemplateUpdate.cs, RobotTemplateUpdate(), PerpetuumException(), if()

### Community 2278 - "Entity (Community 2278)"
Cohesion: 0.83
Nodes (4): InsuranceLabels.cs, InsuranceLabels.cs, LabelMeta(), Perpetuum.AdminTool.Economy

### Community 2284 - "Entity (Community 2284)"
Cohesion: 0.50
Nodes (4): SensorDampenerModule.cs, if(), SensorDampenerModule(), AddProperty()

### Community 2280 - "Entity (Community 2280)"
Cohesion: 0.50
Nodes (4): GameRootEnvironment.cs, catch(), Perpetuum.Tests.Integration.Infrastructure, TryLoad()

### Community 2283 - "Entity (Community 2283)"
Cohesion: 0.50
Nodes (4): WebberModule.cs, WebberModule(), OnError(), if()

### Community 2281 - "Entity (Community 2281)"
Cohesion: 0.83
Nodes (4): HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI.cs, HarvestingIndustrialTurretAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2282 - "Entity (Community 2282)"
Cohesion: 0.83
Nodes (4): EconomyWealthRow.cs, EconomyWealthRow.cs, EconomyWealthRow, Perpetuum.AdminTool.Economy

### Community 2279 - "Entity (Community 2279)"
Cohesion: 0.83
Nodes (4): RobotTemplateServices.cs, RobotTemplateServices.cs, RobotTemplateServices, Perpetuum.Bootstrapper

### Community 2152 - "Entity (Community 2152)"
Cohesion: 0.50
Nodes (4): MissionProcessorGetOptions.cs, foreach(), for(), if()

### Community 2154 - "Entity (Community 2154)"
Cohesion: 0.83
Nodes (4): MissionProcessorGangCache.cs, MissionProcessorGangCache.cs, Perpetuum.Services.MissionEngine.MissionProcessorObjects, GetGangMembersCached()

### Community 2155 - "Entity (Community 2155)"
Cohesion: 0.50
Nodes (4): SensorBoosterModule.cs, AddProperty(), SensorBoosterModule(), OnApplyingEffect()

### Community 2156 - "Entity (Community 2156)"
Cohesion: 0.50
Nodes (4): TerraformableAltitude.cs, CalculateBarrier(), BarrierInfo(), TerraformableAltitude()

### Community 2151 - "Entity (Community 2151)"
Cohesion: 0.83
Nodes (4): DefaultDisposable.cs, DefaultDisposable.cs, Dispose(), Perpetuum.Threading

### Community 2153 - "Entity (Community 2153)"
Cohesion: 0.50
Nodes (4): CycleTimeProperty.cs, ApplyEffectModifiers(), Perpetuum.Modules.ModuleProperties, CalculateValue()

### Community 2300 - "Entity (Community 2300)"
Cohesion: 0.50
Nodes (4): PassableMapBuilder.cs, foreach(), if(), PassableMapBuilder()

### Community 2294 - "Entity (Community 2294)"
Cohesion: 0.50
Nodes (4): AutoMarketTradeListViewModel.cs, RefreshDerivedAsync(), foreach(), if()

### Community 2295 - "Entity (Community 2295)"
Cohesion: 0.50
Nodes (4): AutoMarketRawMaterialsViewModel.cs, if(), OnPropertyChanged(), QueueSave()

### Community 2296 - "Entity (Community 2296)"
Cohesion: 0.83
Nodes (4): AccountWalletFactory.cs, AccountWalletFactory.cs, Perpetuum.Accounting, AccountWalletFactory()

### Community 2292 - "Entity (Community 2292)"
Cohesion: 0.83
Nodes (4): AutoMarketGatherRow.cs, AutoMarketGatherRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketGatherRow

### Community 2297 - "Entity (Community 2297)"
Cohesion: 0.50
Nodes (4): SeasonLeaderboardRewardRow.cs, Perpetuum.AdminTool.Seasons, OnSelectedEquipmentSetChanged(), OnSelectedPackageChanged()

### Community 2298 - "Entity (Community 2298)"
Cohesion: 0.83
Nodes (4): TrainingReward.cs, TrainingReward.cs, Perpetuum.Zones.Training.Reward, TrainingReward()

### Community 2299 - "Entity (Community 2299)"
Cohesion: 0.50
Nodes (4): RemoteCommand.cs, ConfirmRetreat(), AddProperty(), if()

### Community 2293 - "Entity (Community 2293)"
Cohesion: 0.50
Nodes (4): EntityDetailViewModel.cs, foreach(), if(), RebuildAvailableFields()

### Community 2353 - "Entity (Community 2353)"
Cohesion: 0.50
Nodes (4): StationaryCombatAI.cs, StationaryCombatAI(), if(), FindHostiles()

### Community 2347 - "Entity (Community 2347)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelation.cs, IRobotTemplateRelation.cs, IRobotTemplateRelation, Perpetuum.Items.Templates

### Community 2349 - "Entity (Community 2349)"
Cohesion: 0.83
Nodes (4): AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel.cs, AddTemplateRelationRowViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2348 - "Entity (Community 2348)"
Cohesion: 0.83
Nodes (4): BinaryStreamExtensions.cs, BinaryStreamExtensions.cs, Perpetuum.Common, AppendProperty()

### Community 2352 - "Entity (Community 2352)"
Cohesion: 0.50
Nodes (4): SocialFriendRequest.cs, PerpetuumException(), using(), CreateMessageToClient()

### Community 2346 - "Entity (Community 2346)"
Cohesion: 0.83
Nodes (4): WeightedEntry.cs, WeightedEntry.cs, WeightedEntry(), Perpetuum.Collections

### Community 2345 - "Entity (Community 2345)"
Cohesion: 0.83
Nodes (4): IRobotTemplateRelations.cs, IRobotTemplateRelations.cs, Perpetuum.Items.Templates, IRobotTemplateRelations

### Community 2350 - "Entity (Community 2350)"
Cohesion: 0.83
Nodes (4): IRobotTemplateReader.cs, IRobotTemplateReader.cs, Perpetuum.Items.Templates, IRobotTemplateReader

### Community 2351 - "Entity (Community 2351)"
Cohesion: 0.50
Nodes (4): EntitiesViewModel.cs, catch(), ReloadAsync(), if()

### Community 2132 - "Entity (Community 2132)"
Cohesion: 0.50
Nodes (4): IndustrialTarget.cs, OnIndustrialValueUpdated(), IndustrialTarget(), if()

### Community 2134 - "Entity (Community 2134)"
Cohesion: 0.83
Nodes (4): AddFlockRowViewModel.cs, AddFlockRowViewModel.cs, Perpetuum.AdminTool.ViewModels, AddFlockRowViewModel()

### Community 2131 - "Entity (Community 2131)"
Cohesion: 0.50
Nodes (4): SessionID.cs, SessionID(), New(), Equals()

### Community 2135 - "Entity (Community 2135)"
Cohesion: 0.83
Nodes (4): WeatherEventMessage.cs, WeatherEventMessage.cs, WeatherEventMessage(), Perpetuum.Services.EventServices.EventMessages

### Community 2133 - "Entity (Community 2133)"
Cohesion: 0.50
Nodes (4): RobotTemplateRepository.cs, LoadAllAsync(), while(), Perpetuum.AdminTool.Templates

### Community 2136 - "Entity (Community 2136)"
Cohesion: 0.50
Nodes (4): RemoteSpawningFlock.cs, GetSpawnPosition(), Perpetuum.Zones.NpcSystem.Flocks, GetHomePosition()

### Community 2119 - "Entity (Community 2119)"
Cohesion: 0.83
Nodes (4): IPresenceConfiguration.cs, IPresenceConfiguration.cs, Perpetuum.Zones.NpcSystem.Presences, IPresenceConfiguration

### Community 2123 - "Entity (Community 2123)"
Cohesion: 0.83
Nodes (4): ConfirmSqlViewModel.cs, ConfirmSqlViewModel.cs, ConfirmSqlViewModel(), Perpetuum.AdminTool.ViewModels

### Community 2120 - "Entity (Community 2120)"
Cohesion: 0.83
Nodes (4): INotifyPresenceExpired.cs, INotifyPresenceExpired.cs, INotifyPresenceExpired, Perpetuum.Zones.NpcSystem.Presences

### Community 2118 - "Entity (Community 2118)"
Cohesion: 0.50
Nodes (4): NewRobotRepository.cs, ChassisBonusRow(), NewRobotRepository(), while()

### Community 2121 - "Entity (Community 2121)"
Cohesion: 0.50
Nodes (4): PackageRepository.cs, while(), PackageUsageRow(), PackageRepository()

### Community 2122 - "Entity (Community 2122)"
Cohesion: 0.50
Nodes (4): StaticSpawnState.cs, OnSpawned(), IsInRange(), Perpetuum.Zones.NpcSystem.Presences.ExpiringStaticPresence

### Community 2079 - "Entity (Community 2079)"
Cohesion: 0.83
Nodes (4): AggregateFieldInfo.cs, AggregateFieldInfo.cs, AggregateFieldInfo, Perpetuum.AdminTool.Entities

### Community 2081 - "Entity (Community 2081)"
Cohesion: 0.50
Nodes (4): CharacterDefaultExtensionHelper.cs, foreach(), Perpetuum.Services.ExtensionService, if()

### Community 2080 - "Entity (Community 2080)"
Cohesion: 0.83
Nodes (4): StatRow.cs, StatRow.cs, StatRow(), Perpetuum.AdminTool.Entities

### Community 2082 - "Entity (Community 2082)"
Cohesion: 0.50
Nodes (4): SqlScriptBuilder.cs, Build(), foreach(), Perpetuum.AdminTool.Editing

### Community 2083 - "Entity (Community 2083)"
Cohesion: 0.50
Nodes (4): NpcStateAnnouncer.cs, WriteNPCStateAnnouncerLog(), NpcStateAnnouncer(), if()

### Community 2084 - "Entity (Community 2084)"
Cohesion: 0.83
Nodes (4): EconomySinkData.cs, EconomySinkData.cs, EconomySinkData, Perpetuum.AdminTool.Economy

### Community 2217 - "Entity (Community 2217)"
Cohesion: 0.50
Nodes (4): ZoneExtensions.Gang.cs, SendPacketToGang(), if(), GetGangMembers()

### Community 2216 - "Entity (Community 2216)"
Cohesion: 0.83
Nodes (4): DiscordIntegrationMessage.cs, DiscordIntegrationMessage.cs, Perpetuum.Services.EventServices.EventMessages, DiscordIntegrationMessage()

### Community 2219 - "Entity (Community 2219)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderData.cs, AutoMarketOrderData.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketOrderData()

### Community 2215 - "Entity (Community 2215)"
Cohesion: 0.83
Nodes (4): DiscoverDeviceMessage.cs, DiscoverDeviceMessage.cs, Encode(), Open.Nat.Upnp.Messages

### Community 2221 - "Entity (Community 2221)"
Cohesion: 0.83
Nodes (4): AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow.cs, AutoMarketPricingTraceRow, Perpetuum.AdminTool.AutoMarket

### Community 2220 - "Entity (Community 2220)"
Cohesion: 0.83
Nodes (4): AutoMarketOrderRow.cs, AutoMarketOrderRow.cs, AutoMarketOrderRow, Perpetuum.AdminTool.AutoMarket

### Community 2218 - "Entity (Community 2218)"
Cohesion: 0.83
Nodes (4): AutoMarketNicFlowRow.cs, AutoMarketNicFlowRow.cs, Perpetuum.AdminTool.AutoMarket, AutoMarketNicFlowRow

### Community 2308 - "Entity (Community 2308)"
Cohesion: 0.83
Nodes (4): IAccountWallet.cs, IAccountWallet.cs, Perpetuum.Accounting, IAccountWallet

### Community 2301 - "Entity (Community 2301)"
Cohesion: 0.83
Nodes (4): PBSControlTower.cs, PBSControlTower.cs, Perpetuum.Zones.PBS.ControlTower, PBSControlTower

### Community 2303 - "Entity (Community 2303)"
Cohesion: 0.50
Nodes (4): TemplateChanges.cs, if(), BuildInsert(), RawSqlChange()

### Community 2307 - "Entity (Community 2307)"
Cohesion: 0.50
Nodes (4): ZoneFixPBS.cs, ZoneFixPBS, Perpetuum.RequestHandlers.Zone, HandleRequest()

### Community 2302 - "Entity (Community 2302)"
Cohesion: 0.83
Nodes (4): CharacterWalletFactory.cs, CharacterWalletFactory.cs, CharacterWalletFactory(), Perpetuum.Accounting.Characters

### Community 2306 - "Entity (Community 2306)"
Cohesion: 0.50
Nodes (4): ZoneFillGroundTypeRandom.cs, SetGroundTypeWithCircle(), if(), for()

### Community 2305 - "Entity (Community 2305)"
Cohesion: 0.50
Nodes (4): ReimburseItem.cs, using(), Perpetuum.RequestHandlers, HandleRequest()

### Community 2304 - "Entity (Community 2304)"
Cohesion: 0.50
Nodes (4): IntervalLayerSaver.cs, SaveLayer(), IntervalLayerSaver(), if()

### Community 2339 - "Entity (Community 2339)"
Cohesion: 0.50
Nodes (4): DictionaryExtensions.cs, while(), foreach(), if()

### Community 2340 - "Entity (Community 2340)"
Cohesion: 0.83
Nodes (4): EconomyVelocityRow.cs, EconomyVelocityRow.cs, EconomyVelocityRow, Perpetuum.AdminTool.Economy

### Community 2341 - "Entity (Community 2341)"
Cohesion: 0.83
Nodes (4): EconomySnapshotRow.cs, EconomySnapshotRow.cs, EconomySnapshotRow, Perpetuum.AdminTool.Economy

### Community 2336 - "Entity (Community 2336)"
Cohesion: 0.83
Nodes (4): GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage.cs, GetPortMappingEntryResponseMessage(), Open.Nat.Upnp.Messages.Responses

### Community 2338 - "Entity (Community 2338)"
Cohesion: 0.50
Nodes (4): CorporationDescription.cs, CorporationDescription, Perpetuum.Groups.Corporations, ToDictionary()

### Community 2343 - "Entity (Community 2343)"
Cohesion: 0.83
Nodes (4): NullAI.cs, NullAI.cs, NullAI(), Perpetuum.Zones.NpcSystem.AI

### Community 2337 - "Entity (Community 2337)"
Cohesion: 0.50
Nodes (4): RobotInventoryTemplate.cs, OnValidate(), Create(), RobotInventoryTemplate()

### Community 2342 - "Entity (Community 2342)"
Cohesion: 0.50
Nodes (4): ModuleTemplate.cs, if(), ModuleTemplate(), Create()

### Community 2335 - "Entity (Community 2335)"
Cohesion: 0.83
Nodes (4): AutoMarketConfigRow.cs, AutoMarketConfigRow.cs, Perpetuum.AdminTool.AutoMarket, OnParamValueChanged()

### Community 2344 - "Entity (Community 2344)"
Cohesion: 0.83
Nodes (4): IRobotTemplateServices.cs, IRobotTemplateServices.cs, Perpetuum.Items.Templates, IRobotTemplateServices

### Community 2238 - "Entity (Community 2238)"
Cohesion: 0.50
Nodes (4): RemoteChannel.cs, RemoteChannelEventHandler(), Equals(), Perpetuum.Zones.RemoteControl

### Community 2237 - "Entity (Community 2237)"
Cohesion: 0.50
Nodes (4): SupportDrone.cs, Perpetuum.Zones.RemoteControl, if(), AcceptVisitor()

### Community 2241 - "Entity (Community 2241)"
Cohesion: 0.50
Nodes (4): GuardIndustrialDroneAI.cs, GuardIndustrialDroneAI(), if(), ToGatheringIndustrialDroneAI()

### Community 2243 - "Entity (Community 2243)"
Cohesion: 0.50
Nodes (4): RetreatIndustrialDroneAI.cs, WriteLog(), RetreatIndustrialDroneAI(), if()

### Community 2244 - "Entity (Community 2244)"
Cohesion: 0.50
Nodes (4): SupportModuleActivator.cs, Perpetuum.Zones.NpcSystem.AI, SupportModuleActivator(), Update()

### Community 2240 - "Entity (Community 2240)"
Cohesion: 0.83
Nodes (4): PunchBagDeployer.cs, PunchBagDeployer.cs, PunchBagDeployer(), Perpetuum.Zones.PunchBags

### Community 2239 - "Entity (Community 2239)"
Cohesion: 0.83
Nodes (4): ExtensionHelper.cs, ExtensionHelper.cs, Perpetuum.Services.ExtensionService, CreateExtensionPointsIncreasedMessage()

### Community 2242 - "Entity (Community 2242)"
Cohesion: 0.83
Nodes (4): PveZone.cs, PveZone.cs, PveZone(), Perpetuum.Zones

### Community 2069 - "Entity (Community 2069)"
Cohesion: 0.83
Nodes (4): ICharacterWallet.cs, ICharacterWallet.cs, Perpetuum.Accounting.Characters, ICharacterWallet

### Community 2071 - "Entity (Community 2071)"
Cohesion: 0.83
Nodes (4): EquipmentSetMemberRow.cs, EquipmentSetMemberRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetMemberRow

### Community 2070 - "Entity (Community 2070)"
Cohesion: 0.83
Nodes (4): DefinitionConfigColumnInfo.cs, DefinitionConfigColumnInfo.cs, Perpetuum.AdminTool.NewItem, DefinitionConfigColumnInfo()

### Community 2088 - "Entity (Community 2088)"
Cohesion: 0.83
Nodes (4): RemoteControlledDroneBehavior.cs, RemoteControlledDroneBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, RemoteControlledDroneBehavior()

### Community 2085 - "Entity (Community 2085)"
Cohesion: 0.83
Nodes (4): NewItemLookups.cs, NewItemLookups.cs, Perpetuum.AdminTool.NewItem, NewItemLookups

### Community 2089 - "Entity (Community 2089)"
Cohesion: 0.83
Nodes (4): PassiveBehavior.cs, PassiveBehavior.cs, PassiveBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2086 - "Entity (Community 2086)"
Cohesion: 0.50
Nodes (4): RetreatCombatDroneAI.cs, RetreatCombatDroneAI(), WriteLog(), if()

### Community 2090 - "Entity (Community 2090)"
Cohesion: 0.83
Nodes (4): NeutralBehavior.cs, NeutralBehavior.cs, Perpetuum.Zones.NpcSystem.AI.Behaviors, NeutralBehavior()

### Community 2087 - "Entity (Community 2087)"
Cohesion: 0.83
Nodes (4): RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior.cs, RemoteControlledTurretBehavior(), Perpetuum.Zones.NpcSystem.AI.Behaviors

### Community 2312 - "Entity (Community 2312)"
Cohesion: 0.83
Nodes (4): IMaterialLayer.cs, IMaterialLayer.cs, IMaterialLayer, Perpetuum.Zones.Terrains.Materials

### Community 2314 - "Entity (Community 2314)"
Cohesion: 0.83
Nodes (4): RobotTemplateReaderExtensions.cs, RobotTemplateReaderExtensions.cs, Perpetuum.Items.Templates, GetByName()

### Community 2310 - "Entity (Community 2310)"
Cohesion: 0.83
Nodes (4): IMtProductRepository.cs, IMtProductRepository.cs, IMtProductRepository, Perpetuum.Accounting

### Community 2316 - "Entity (Community 2316)"
Cohesion: 0.50
Nodes (4): TechTreeUnlock.cs, PerpetuumException(), TechTreeUnlock(), if()

### Community 2315 - "Entity (Community 2315)"
Cohesion: 0.50
Nodes (4): RobotComponentTemplate.cs, foreach(), if(), RobotComponentTemplate()

### Community 2309 - "Entity (Community 2309)"
Cohesion: 0.50
Nodes (4): WallBuilderModule.cs, ForceGrowWall(), WallBuilderModule(), if()

### Community 2311 - "Entity (Community 2311)"
Cohesion: 0.50
Nodes (4): MobileTeleportDeployer.cs, CreateDeployableItem(), Perpetuum.Zones.Teleporting, if()

### Community 2313 - "Entity (Community 2313)"
Cohesion: 0.50
Nodes (4): PBSSetOnline.cs, PBSSetOnline, Perpetuum.RequestHandlers.Zone.PBS, HandleRequest()

### Community 2288 - "Entity (Community 2288)"
Cohesion: 0.50
Nodes (4): PersistentArtifactGenerator.cs, ArtifactSpawnRate(), if(), PersistentArtifactGenerator()

### Community 2287 - "Entity (Community 2287)"
Cohesion: 0.83
Nodes (4): RobotTemplateRelation.cs, RobotTemplateRelation.cs, RobotTemplateRelation, Perpetuum.Items.Templates

### Community 2290 - "Entity (Community 2290)"
Cohesion: 0.50
Nodes (4): Hostile.cs, OnThreatUpdated(), Hostile(), if()

### Community 2285 - "Entity (Community 2285)"
Cohesion: 0.83
Nodes (4): PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection.cs, PerpetuumStaticsCollection, Perpetuum.Tests.Infrastructure

### Community 2289 - "Entity (Community 2289)"
Cohesion: 0.50
Nodes (4): HunterApproachAI.cs, HunterApproachAI(), if(), RepathToTarget()

### Community 2291 - "Entity (Community 2291)"
Cohesion: 0.50
Nodes (4): ExcavatorModule.cs, SetupEffect(), Perpetuum.Modules.EffectModules, ExcavatorModule()

### Community 2286 - "Entity (Community 2286)"
Cohesion: 0.50
Nodes (4): HomingAI.cs, HomingAI(), WriteLog(), if()

### Community 2231 - "Entity (Community 2231)"
Cohesion: 0.50
Nodes (4): ItemDeployer.cs, Deploy(), LogTransaction(), ItemDeployer()

### Community 2232 - "Entity (Community 2232)"
Cohesion: 0.83
Nodes (4): IMarketInfoService.cs, IMarketInfoService.cs, Perpetuum.Services.MarketEngine, IMarketInfoService

### Community 2233 - "Entity (Community 2233)"
Cohesion: 0.83
Nodes (4): UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs.cs, UnitUpdatedEventArgs, Perpetuum.Units

### Community 2235 - "Entity (Community 2235)"
Cohesion: 0.83
Nodes (4): ArtifactScanResult.cs, ArtifactScanResult.cs, ArtifactScanResult, Perpetuum.Zones.Artifacts.Scanners

### Community 2230 - "Entity (Community 2230)"
Cohesion: 0.83
Nodes (4): EconomyMarketData.cs, EconomyMarketData.cs, EconomyMarketData, Perpetuum.AdminTool.Economy

### Community 2234 - "Entity (Community 2234)"
Cohesion: 0.50
Nodes (4): DateTimeRange.cs, DateTimeRange(), if(), Equals()

### Community 2236 - "Entity (Community 2236)"
Cohesion: 0.83
Nodes (4): IBlobableUnit.cs, IBlobableUnit.cs, IBlobableUnit, Perpetuum.Zones.Blobs

### Community 2382 - "Entity (Community 2382)"
Cohesion: 0.50
Nodes (4): SetIntrusionSiteMessage.cs, using(), HandleRequest(), Perpetuum.RequestHandlers.Intrusion

### Community 2377 - "Entity (Community 2377)"
Cohesion: 0.83
Nodes (4): AppSettings.cs, AppSettings.cs, AppSettings, Perpetuum.AdminTool.Settings

### Community 2380 - "Entity (Community 2380)"
Cohesion: 0.50
Nodes (4): AuraEffect.cs, SetupEffect(), if(), ApplyEffectToTargets()

### Community 2379 - "Entity (Community 2379)"
Cohesion: 0.50
Nodes (4): MarketCancelItem.cs, using(), Perpetuum.RequestHandlers.Markets, HandleRequest()

### Community 2381 - "Entity (Community 2381)"
Cohesion: 0.50
Nodes (4): RobotTemplateSlotViewModel.cs, foreach(), RebuildAmmoPicks(), if()

### Community 2375 - "Entity (Community 2375)"
Cohesion: 0.50
Nodes (4): MarketItemsInRange.cs, foreach(), HandleRequest(), Perpetuum.RequestHandlers.Markets

### Community 2374 - "Entity (Community 2374)"
Cohesion: 0.83
Nodes (4): BlobEmitter.cs, BlobEmitter.cs, BlobEmitter(), Perpetuum.Zones.Blobs.BlobEmitters

### Community 2373 - "Entity (Community 2373)"
Cohesion: 0.50
Nodes (4): SeasonAdminCommandHandlers.cs, if(), SeasonRepository(), SendMessageToAll()

### Community 2378 - "Entity (Community 2378)"
Cohesion: 0.50
Nodes (4): RobotTemplate.cs, foreach(), RobotTemplate(), if()

### Community 2376 - "Entity (Community 2376)"
Cohesion: 0.50
Nodes (4): ZoneCheckRoaming.cs, Perpetuum.RequestHandlers.Zone, ZoneCheckRoaming, HandleRequest()

### Community 2188 - "Entity (Community 2188)"
Cohesion: 0.50
Nodes (4): Wallet.cs, SetBalance(), if(), OnBalanceUpdating()

### Community 2191 - "Entity (Community 2191)"
Cohesion: 0.50
Nodes (4): RandomSpawningExpiringPresence.cs, InitStateMachine(), RandomSpawningExpiringPresence(), ResetDynamicDespawnTimer()

### Community 2189 - "Entity (Community 2189)"
Cohesion: 0.83
Nodes (4): ActivityEvent.cs, ActivityEvent.cs, Perpetuum.Services.Seasons, ActivityEvent()

### Community 2190 - "Entity (Community 2190)"
Cohesion: 0.50
Nodes (4): ProductionDescription.cs, foreach(), ProductionDescription(), if()

### Community 2187 - "Entity (Community 2187)"
Cohesion: 0.50
Nodes (4): EscortCombatDroneAI.cs, EscortCombatDroneAI(), if(), WriteLog()

### Community 2186 - "Entity (Community 2186)"
Cohesion: 0.50
Nodes (4): ISessionManager.cs, GetByCharacter(), GetByAccount(), IsOnline()

### Community 2407 - "Entity (Community 2407)"
Cohesion: 0.50
Nodes (4): NPCCheckCondition.cs, NPCCheckCondition, HandleRequest(), Perpetuum.RequestHandlers.Zone

### Community 2405 - "Entity (Community 2405)"
Cohesion: 0.50
Nodes (4): AccountRepository.cs, Get(), CreateAccountFromRecord(), if()

### Community 2408 - "Entity (Community 2408)"
Cohesion: 0.50
Nodes (4): PBSCheckDeployment.cs, Perpetuum.RequestHandlers.Zone.PBS, PBSCheckDeployment, HandleRequest()

### Community 2406 - "Entity (Community 2406)"
Cohesion: 0.50
Nodes (4): TimeRange.cs, Equals(), if(), TimeRange()

### Community 2413 - "Entity (Community 2413)"
Cohesion: 0.50
Nodes (4): ContentInvariantTests.cs, COUNT(), EXISTS(), new()

### Community 2409 - "Entity (Community 2409)"
Cohesion: 0.50
Nodes (4): ListContainer.cs, catch(), Perpetuum.RequestHandlers, if()

### Community 2412 - "Entity (Community 2412)"
Cohesion: 0.50
Nodes (4): MovePlayer.cs, HandleRequest(), Perpetuum.RequestHandlers.Zone, using()

### Community 2411 - "Entity (Community 2411)"
Cohesion: 0.83
Nodes (4): AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow.cs, AutoMarketCoveredMaterialRow, Perpetuum.AdminTool.AutoMarket

### Community 2410 - "Entity (Community 2410)"
Cohesion: 0.50
Nodes (4): CorporationSetMemberRole.cs, Perpetuum.RequestHandlers.Corporations, HandleRequest(), using()

### Community 2414 - "Entity (Community 2414)"
Cohesion: 0.83
Nodes (4): SetBonusThreshold.cs, SetBonusThreshold.cs, Perpetuum.Robots.EquipmentSets, SetBonusThreshold()

### Community 2384 - "Entity (Community 2384)"
Cohesion: 0.83
Nodes (4): RequestMessageBase.cs, RequestMessageBase.cs, Open.Nat.Upnp, ToXml()

### Community 2389 - "Entity (Community 2389)"
Cohesion: 0.50
Nodes (4): TranslationsViewModel.cs, catch(), OnPropertyChanged(), if()

### Community 2385 - "Entity (Community 2385)"
Cohesion: 0.50
Nodes (4): CorporationLeave.cs, HandleRequest(), using(), Perpetuum.RequestHandlers.Corporations

### Community 2388 - "Entity (Community 2388)"
Cohesion: 0.50
Nodes (4): ItemErrorNotifier.cs, AddError(), Perpetuum.Items, Dispose()

### Community 2392 - "Entity (Community 2392)"
Cohesion: 0.83
Nodes (4): StandingInfo.cs, StandingInfo.cs, StandingInfo(), Perpetuum.Services.Standing

### Community 2391 - "Entity (Community 2391)"
Cohesion: 0.83
Nodes (4): DatabaseCollection.cs, DatabaseCollection.cs, Perpetuum.Tests.Integration.Infrastructure, DatabaseCollection

### Community 2383 - "Entity (Community 2383)"
Cohesion: 0.83
Nodes (4): TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow.cs, TodaysDailyObjectiveRow(), Perpetuum.AdminTool.Seasons

### Community 2390 - "Entity (Community 2390)"
Cohesion: 0.50
Nodes (4): ItemHelper.cs, ItemHelper(), return(), CreateItem()

### Community 2387 - "Entity (Community 2387)"
Cohesion: 0.50
Nodes (4): BaseReown.cs, ReownDefaultStructure(), if(), BaseReown()

### Community 2386 - "Entity (Community 2386)"
Cohesion: 0.83
Nodes (4): IHostStateService.cs, IHostStateService.cs, Perpetuum.Host, IHostStateService

### Community 2172 - "Entity (Community 2172)"
Cohesion: 0.50
Nodes (4): RobotInfoPacketBuilder.cs, foreach(), Perpetuum.Robots, Build()

### Community 2173 - "Entity (Community 2173)"
Cohesion: 0.83
Nodes (4): PresenceExtensions.cs, PresenceExtensions.cs, GetPresenceOrThrow(), Perpetuum.Zones.NpcSystem.Presences

### Community 2174 - "Entity (Community 2174)"
Cohesion: 0.83
Nodes (4): IPositionFinder.cs, IPositionFinder.cs, IPositionFinder, Perpetuum.Zones.Finders

### Community 2175 - "Entity (Community 2175)"
Cohesion: 0.83
Nodes (4): IAreaFinder.cs, IAreaFinder.cs, IAreaFinder, Perpetuum.Zones.Finders

### Community 2176 - "Entity (Community 2176)"
Cohesion: 0.50
Nodes (4): OptionalPropertyExtensions.cs, Perpetuum.Units, WriteToStream(), TryGetOptionalPropertiesForLooting()

### Community 2177 - "Entity (Community 2177)"
Cohesion: 0.83
Nodes (4): TransportAssignmentExtensions.cs, TransportAssignmentExtensions.cs, ToDictionary(), Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2100 - "Entity (Community 2100)"
Cohesion: 0.83
Nodes (4): GameTimeMessage.cs, GameTimeMessage.cs, Perpetuum.Services.EventServices.EventMessages, GameTimeMessage()

### Community 2103 - "Entity (Community 2103)"
Cohesion: 0.83
Nodes (4): ISparkRepository.cs, ISparkRepository.cs, Perpetuum.Services.Sparks, ISparkRepository

### Community 2101 - "Entity (Community 2101)"
Cohesion: 0.50
Nodes (4): FalloffProperty.cs, ApplyEffectModifiers(), CalculateValue(), Perpetuum.Modules.ModuleProperties

### Community 2102 - "Entity (Community 2102)"
Cohesion: 0.50
Nodes (4): ActiveModule.Ammo.cs, SetAmmo(), if(), SendAmmoUpdatePacketToPlayer()

### Community 2099 - "Entity (Community 2099)"
Cohesion: 0.50
Nodes (4): HarvestingAmountModifierProperty.cs, HarvestingAmountModifierProperty(), AddEffectModifier(), if()

### Community 2328 - "Entity (Community 2328)"
Cohesion: 0.50
Nodes (4): IEntityFactory.cs, IEntityFactory, Perpetuum.EntityFramework, IEntityServices

### Community 2331 - "Entity (Community 2331)"
Cohesion: 0.83
Nodes (4): PresencePickItem.cs, PresencePickItem.cs, PresencePickItem, Perpetuum.AdminTool.Common

### Community 2327 - "Entity (Community 2327)"
Cohesion: 0.83
Nodes (4): ZoneSpawnPickItem.cs, ZoneSpawnPickItem.cs, ZoneSpawnPickItem, Perpetuum.AdminTool.Common

### Community 2332 - "Entity (Community 2332)"
Cohesion: 0.83
Nodes (4): AppSession.cs, AppSession.cs, Perpetuum.AdminTool, AppSession

### Community 2333 - "Entity (Community 2333)"
Cohesion: 0.83
Nodes (4): AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem.cs, AddAutoMarketItemPickItem, Perpetuum.AdminTool.AutoMarket

### Community 2329 - "Entity (Community 2329)"
Cohesion: 0.83
Nodes (4): IEntity.cs, IEntity.cs, IEntity, Perpetuum.EntityFramework

### Community 2334 - "Entity (Community 2334)"
Cohesion: 0.83
Nodes (4): AutoMarketLabels.cs, AutoMarketLabels.cs, LabelMeta(), Perpetuum.AdminTool.AutoMarket

### Community 2330 - "Entity (Community 2330)"
Cohesion: 0.83
Nodes (4): HostInfo.cs, HostInfo.cs, Perpetuum.Host, GetLastOnline()

### Community 2509 - "Entity (Community 2509)"
Cohesion: 1.00
Nodes (3): Perpetuum.cs, Perpetuum, Perpetuum.cs

### Community 2521 - "Entity (Community 2521)"
Cohesion: 0.67
Nodes (3): AssaultRemoteControllerModule.cs, AddProperty(), AssaultRemoteControllerModule()

### Community 2508 - "Entity (Community 2508)"
Cohesion: 1.00
Nodes (3): PathFinderNodeType.cs, PathFinderNodeType.cs, Perpetuum.PathFinders

### Community 2511 - "Entity (Community 2511)"
Cohesion: 0.67
Nodes (3): MarketPriceCollector.cs, if(), MarketPriceCollector()

### Community 2510 - "Entity (Community 2510)"
Cohesion: 0.67
Nodes (3): PortalSpawner.cs, if(), PortalSpawner()

### Community 2507 - "Entity (Community 2507)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host.Requests, RequestHandlerFactory.cs, RequestHandlerFactory.cs

### Community 2522 - "Entity (Community 2522)"
Cohesion: 0.67
Nodes (3): MissionPayOutLog.cs, foreach(), MissionPayOutLogEntry()

### Community 2515 - "Entity (Community 2515)"
Cohesion: 1.00
Nodes (3): LootContainerType.cs, Perpetuum.Services.Looting, LootContainerType.cs

### Community 2520 - "Entity (Community 2520)"
Cohesion: 1.00
Nodes (3): MissionEnums.cs, MissionEnums.cs, Perpetuum.Services.MissionEngine

### Community 2516 - "Entity (Community 2516)"
Cohesion: 1.00
Nodes (3): MailFolder.cs, Perpetuum.Services.Mail, MailFolder.cs

### Community 2517 - "Entity (Community 2517)"
Cohesion: 1.00
Nodes (3): ArtifactType.cs, Perpetuum.ExportedTypes, ArtifactType.cs

### Community 2513 - "Entity (Community 2513)"
Cohesion: 0.67
Nodes (3): HunterRetreatAI.cs, HunterRetreatAI(), if()

### Community 2519 - "Entity (Community 2519)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitDataType.cs, UnitDataType.cs

### Community 2518 - "Entity (Community 2518)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Mail, MailType.cs, MailType.cs

### Community 2514 - "Entity (Community 2514)"
Cohesion: 0.67
Nodes (3): CycleTimeProperty.cs, if(), CycleTimeProperty()

### Community 2512 - "Entity (Community 2512)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Insurance, InsuranceType.cs, InsuranceType.cs

### Community 2477 - "Entity (Community 2477)"
Cohesion: 1.00
Nodes (3): ServerMessageType.cs, Perpetuum.Services.Relay, ServerMessageType.cs

### Community 2465 - "Entity (Community 2465)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneCommand.cs, ZoneCommand.cs

### Community 2470 - "Entity (Community 2470)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorFactory.cs, MineralNodeGeneratorFactory(), Create()

### Community 2468 - "Entity (Community 2468)"
Cohesion: 1.00
Nodes (3): PreMadeMailNames.cs, PreMadeMailNames.cs, Perpetuum.Services.Mail

### Community 2467 - "Entity (Community 2467)"
Cohesion: 1.00
Nodes (3): TeleportDescriptionType.cs, TeleportDescriptionType.cs, Perpetuum.Zones.Teleporting

### Community 2466 - "Entity (Community 2466)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Terraforming, ITerraformHandler.cs, ITerraformHandler.cs

### Community 2464 - "Entity (Community 2464)"
Cohesion: 1.00
Nodes (3): PBSEnergyState.cs, Perpetuum.Zones.PBS, PBSEnergyState.cs

### Community 2469 - "Entity (Community 2469)"
Cohesion: 1.00
Nodes (3): MineralExtractionType.cs, Perpetuum.Zones.Terrains.Materials.Minerals, MineralExtractionType.cs

### Community 2471 - "Entity (Community 2471)"
Cohesion: 0.67
Nodes (3): OutpostFacilities.cs, OutpostReprocessor(), GetFacilityPoint()

### Community 2474 - "Entity (Community 2474)"
Cohesion: 1.00
Nodes (3): ObservableExtensions.cs, ObservableExtensions.cs, Perpetuum.Reactive

### Community 2472 - "Entity (Community 2472)"
Cohesion: 0.67
Nodes (3): PlayerMovement.cs, PlayerMovement(), if()

### Community 2473 - "Entity (Community 2473)"
Cohesion: 0.67
Nodes (3): CharacterDefaultExtensionHelper.cs, CharacterDefaultExtensionHelper(), IsStartingExtension()

### Community 2463 - "Entity (Community 2463)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, Visibility.cs, Visibility.cs

### Community 2475 - "Entity (Community 2475)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices, EventType.cs, EventType.cs

### Community 2476 - "Entity (Community 2476)"
Cohesion: 1.00
Nodes (3): ServerMessageRecipient.cs, Perpetuum.Services.Relay, ServerMessageRecipient.cs

### Community 2570 - "Entity (Community 2570)"
Cohesion: 0.67
Nodes (3): AccountUpdate.cs, if(), AccountUpdate()

### Community 2560 - "Entity (Community 2560)"
Cohesion: 0.67
Nodes (3): OneLocationTest.cs, OneLocationTest(), if()

### Community 2562 - "Entity (Community 2562)"
Cohesion: 0.67
Nodes (3): ItemErrorNotifier.cs, ItemErrorNotifier(), if()

### Community 2561 - "Entity (Community 2561)"
Cohesion: 0.67
Nodes (3): PropertyModifierCollection.cs, PropertyModifierCollection(), if()

### Community 2559 - "Entity (Community 2559)"
Cohesion: 0.67
Nodes (3): BaseSetDockingRights.cs, BaseSetDockingRights(), if()

### Community 2563 - "Entity (Community 2563)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsView.xaml.cs, OnRemoveClick(), if()

### Community 2558 - "Entity (Community 2558)"
Cohesion: 1.00
Nodes (3): Keywords.cs, Perpetuum, Keywords.cs

### Community 2557 - "Entity (Community 2557)"
Cohesion: 0.67
Nodes (3): ZoneCheckRoaming.cs, if(), CheckRoamingConditions()

### Community 2565 - "Entity (Community 2565)"
Cohesion: 1.00
Nodes (3): EffectType.cs, Perpetuum.ExportedTypes, EffectType.cs

### Community 2569 - "Entity (Community 2569)"
Cohesion: 1.00
Nodes (3): ExtensionNames.cs, ExtensionNames.cs, Perpetuum.ExportedTypes

### Community 2568 - "Entity (Community 2568)"
Cohesion: 0.67
Nodes (3): PBSSetOnline.cs, using(), if()

### Community 2556 - "Entity (Community 2556)"
Cohesion: 0.67
Nodes (3): MarketItemsInRange.cs, if(), MarketItemsInRange()

### Community 2555 - "Entity (Community 2555)"
Cohesion: 0.67
Nodes (3): MarketCreateBuyOrder.cs, MarketCreateBuyOrder(), if()

### Community 2554 - "Entity (Community 2554)"
Cohesion: 0.67
Nodes (3): MarketCancelItem.cs, MarketCancelItem(), if()

### Community 2564 - "Entity (Community 2564)"
Cohesion: 1.00
Nodes (3): Perpetuum.Bootstrapper, ContainerBuilderExtensions.cs, ContainerBuilderExtensions.cs

### Community 2567 - "Entity (Community 2567)"
Cohesion: 0.67
Nodes (3): HostOnlineStateWriter.cs, UpdateHostStateToDb(), HostOnlineStateWriter()

### Community 2566 - "Entity (Community 2566)"
Cohesion: 1.00
Nodes (3): Perpetuum.Host, HostState.cs, HostState.cs

### Community 2674 - "Entity (Community 2674)"
Cohesion: 0.67
Nodes (3): ChannelMessageHandler.cs, using(), SendMessage()

### Community 2678 - "Entity (Community 2678)"
Cohesion: 0.67
Nodes (3): RobotInfoPacketBuilder.cs, AppendRobotProperties(), RobotInfoPacketBuilder()

### Community 2684 - "Entity (Community 2684)"
Cohesion: 1.00
Nodes (3): ChannelNotify.cs, ChannelNotify.cs, Perpetuum.Services.Channels

### Community 2686 - "Entity (Community 2686)"
Cohesion: 1.00
Nodes (3): BlockingFlags.cs, BlockingFlags.cs, Perpetuum.Zones.Terrains

### Community 2679 - "Entity (Community 2679)"
Cohesion: 1.00
Nodes (3): RobotComponentType.cs, RobotComponentType.cs, Perpetuum.Robots

### Community 2671 - "Entity (Community 2671)"
Cohesion: 1.00
Nodes (3): RelayState.cs, Perpetuum.Services.Relay, RelayState.cs

### Community 2682 - "Entity (Community 2682)"
Cohesion: 0.67
Nodes (3): EquipmentSetRepository.cs, EquipmentSetRepository(), while()

### Community 2683 - "Entity (Community 2683)"
Cohesion: 1.00
Nodes (3): ReinforcementType.cs, ReinforcementType.cs, Perpetuum.Zones.NpcSystem.Reinforcements

### Community 2689 - "Entity (Community 2689)"
Cohesion: 1.00
Nodes (3): IndustrialPrimaryLockSelectionStrategy.cs, IndustrialPrimaryLockSelectionStrategy.cs, Perpetuum.Zones.NpcSystem.TargettingStrategies

### Community 2687 - "Entity (Community 2687)"
Cohesion: 1.00
Nodes (3): DefinitionConfigRow.cs, DefinitionConfigRow.cs, Perpetuum.AdminTool.NewItem

### Community 2670 - "Entity (Community 2670)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.ProductionEngine, ProductionEnums.cs, ProductionEnums.cs

### Community 2673 - "Entity (Community 2673)"
Cohesion: 1.00
Nodes (3): ChannelType.cs, Perpetuum.Services.Channels, ChannelType.cs

### Community 2677 - "Entity (Community 2677)"
Cohesion: 1.00
Nodes (3): SeasonServiceLocator.cs, Perpetuum.Services.Seasons, SeasonServiceLocator.cs

### Community 2690 - "Entity (Community 2690)"
Cohesion: 1.00
Nodes (3): EnablerExtensionRow.cs, Perpetuum.AdminTool.NewItem, EnablerExtensionRow.cs

### Community 2681 - "Entity (Community 2681)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Trading, TradeState.cs, TradeState.cs

### Community 2669 - "Entity (Community 2669)"
Cohesion: 0.67
Nodes (3): ProductionHelper.cs, if(), foreach()

### Community 2675 - "Entity (Community 2675)"
Cohesion: 1.00
Nodes (3): ChannelMemberRole.cs, ChannelMemberRole.cs, Perpetuum.Services.Channels

### Community 2676 - "Entity (Community 2676)"
Cohesion: 0.67
Nodes (3): ChannelManagerExtensions.cs, SetMemberRole(), JoinChannel()

### Community 2692 - "Entity (Community 2692)"
Cohesion: 1.00
Nodes (3): TechTreePlacementRow.cs, TechTreePlacementRow.cs, Perpetuum.AdminTool.NewItem

### Community 2691 - "Entity (Community 2691)"
Cohesion: 1.00
Nodes (3): NewComponentRow.cs, Perpetuum.AdminTool.NewItem, NewComponentRow.cs

### Community 2672 - "Entity (Community 2672)"
Cohesion: 0.67
Nodes (3): ProducerConsumerCollectionExtensions.cs, Perpetuum, foreach()

### Community 2680 - "Entity (Community 2680)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.Presences, PresenceType.cs, PresenceType.cs

### Community 2688 - "Entity (Community 2688)"
Cohesion: 0.67
Nodes (3): IndustrialStrategies.cs, TrySetPrimaryLock(), if()

### Community 2685 - "Entity (Community 2685)"
Cohesion: 0.67
Nodes (3): AltitudeLayer.cs, AltitudeLayer(), GetAltitudeAsDouble()

### Community 2634 - "Entity (Community 2634)"
Cohesion: 0.67
Nodes (3): DefaultLogEventFormatter.cs, CreateExceptionString(), if()

### Community 2633 - "Entity (Community 2633)"
Cohesion: 0.67
Nodes (3): NpcLootViewModel.cs, if(), foreach()

### Community 2644 - "Entity (Community 2644)"
Cohesion: 0.67
Nodes (3): RemoteControlledCreature.cs, RemoteControlledCreature(), if()

### Community 2628 - "Entity (Community 2628)"
Cohesion: 0.67
Nodes (3): GZip.cs, using(), Compress()

### Community 2629 - "Entity (Community 2629)"
Cohesion: 1.00
Nodes (3): ContainerAccess.cs, Perpetuum.Containers, ContainerAccess.cs

### Community 2647 - "Entity (Community 2647)"
Cohesion: 0.67
Nodes (3): AggressorAI.cs, AggressorAI(), if()

### Community 2630 - "Entity (Community 2630)"
Cohesion: 0.67
Nodes (3): GangUpdatePacketBuilder.cs, GangUpdatePacketBuilder(), if()

### Community 2646 - "Entity (Community 2646)"
Cohesion: 0.67
Nodes (3): EncryptedTcpConnection.cs, ProcessData(), EncryptedTcpConnection()

### Community 2632 - "Entity (Community 2632)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UpdatePacketControl.cs, UpdatePacketControl.cs

### Community 2645 - "Entity (Community 2645)"
Cohesion: 0.67
Nodes (3): RemoteChannel.cs, if(), RemoteChannel()

### Community 2643 - "Entity (Community 2643)"
Cohesion: 0.67
Nodes (3): SupportDrone.cs, IsHostile(), SupportDrone()

### Community 2641 - "Entity (Community 2641)"
Cohesion: 1.00
Nodes (3): ZoneType.cs, ZoneType.cs, Perpetuum.Zones

### Community 2639 - "Entity (Community 2639)"
Cohesion: 0.67
Nodes (3): EnergyVampireModule.cs, EnergyVampireModule(), if()

### Community 2636 - "Entity (Community 2636)"
Cohesion: 0.67
Nodes (3): EntityComparer.cs, if(), EntityComparer()

### Community 2627 - "Entity (Community 2627)"
Cohesion: 1.00
Nodes (3): TransactionType.cs, TransactionType.cs, Perpetuum.Common.Loggers.Transaction

### Community 2631 - "Entity (Community 2631)"
Cohesion: 1.00
Nodes (3): GangRole.cs, GangRole.cs, Perpetuum.Groups.Gangs

### Community 2640 - "Entity (Community 2640)"
Cohesion: 0.67
Nodes (3): CoreRecharger.cs, RechargeCore(), if()

### Community 2638 - "Entity (Community 2638)"
Cohesion: 0.67
Nodes (3): SelfDestructModule.cs, if(), SelfDestructModule()

### Community 2642 - "Entity (Community 2642)"
Cohesion: 1.00
Nodes (3): CoreAcceptHandler.cs, Perpetuum.Zones.PBS, CoreAcceptHandler.cs

### Community 2635 - "Entity (Community 2635)"
Cohesion: 1.00
Nodes (3): NewEntityViewModel.cs, NewEntityViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2637 - "Entity (Community 2637)"
Cohesion: 1.00
Nodes (3): DamageType.cs, Perpetuum.Modules.Weapons, DamageType.cs

### Community 2588 - "Entity (Community 2588)"
Cohesion: 0.67
Nodes (3): IEntityFactory.cs, Create(), CreateWithRandomEID()

### Community 2577 - "Entity (Community 2577)"
Cohesion: 0.67
Nodes (3): ZoneCreateTeleportColumn.cs, using(), if()

### Community 2579 - "Entity (Community 2579)"
Cohesion: 0.67
Nodes (3): MarketRemoveItems.cs, if(), MarketRemoveItems()

### Community 2580 - "Entity (Community 2580)"
Cohesion: 1.00
Nodes (3): CorporationRole.cs, CorporationRole.cs, Perpetuum.Groups.Corporations

### Community 2587 - "Entity (Community 2587)"
Cohesion: 0.67
Nodes (3): NpcLootView.xaml.cs, OnRemoveClick(), if()

### Community 2582 - "Entity (Community 2582)"
Cohesion: 0.67
Nodes (3): SeasonLeaderboardRewardRow.cs, if(), OnPropertyChanged()

### Community 2578 - "Entity (Community 2578)"
Cohesion: 1.00
Nodes (3): Perpetuum.RequestHandlers, Perpetuum.RequestHandlers.cs, Perpetuum.RequestHandlers.cs

### Community 2583 - "Entity (Community 2583)"
Cohesion: 1.00
Nodes (3): TerrainControlFlags.cs, Perpetuum.Zones.Terrains, TerrainControlFlags.cs

### Community 2586 - "Entity (Community 2586)"
Cohesion: 0.67
Nodes (3): StackTo.cs, using(), if()

### Community 2584 - "Entity (Community 2584)"
Cohesion: 1.00
Nodes (3): EpForActivityType.cs, EpForActivityType.cs, Perpetuum

### Community 2574 - "Entity (Community 2574)"
Cohesion: 0.67
Nodes (3): CorporationLeave.cs, CorporationLeave(), if()

### Community 2581 - "Entity (Community 2581)"
Cohesion: 0.67
Nodes (3): FlocksViewModel.cs, foreach(), if()

### Community 2585 - "Entity (Community 2585)"
Cohesion: 1.00
Nodes (3): ErrorCodes.cs, ErrorCodes.cs, Perpetuum

### Community 2576 - "Entity (Community 2576)"
Cohesion: 0.67
Nodes (3): SparkRemove.cs, if(), SparkRemove()

### Community 2572 - "Entity (Community 2572)"
Cohesion: 1.00
Nodes (3): CharacterConstants.cs, Perpetuum.Accounting.Characters, CharacterConstants.cs

### Community 2571 - "Entity (Community 2571)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Alliances, AllianceRole.cs, AllianceRole.cs

### Community 2575 - "Entity (Community 2575)"
Cohesion: 0.67
Nodes (3): SparkUnlock.cs, SparkUnlock(), if()

### Community 2573 - "Entity (Community 2573)"
Cohesion: 0.67
Nodes (3): CorporationDonate.cs, CorporationDonate(), if()

### Community 2483 - "Entity (Community 2483)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.CombatLogs, CombatEventHandler.cs, CombatEventHandler.cs

### Community 2485 - "Entity (Community 2485)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, ChannelCommand.cs, ChannelCommand.cs

### Community 2489 - "Entity (Community 2489)"
Cohesion: 1.00
Nodes (3): CombatLogType.cs, Perpetuum.Units, CombatLogType.cs

### Community 2478 - "Entity (Community 2478)"
Cohesion: 0.67
Nodes (3): WaypointMovement.cs, if(), WaypointMovement()

### Community 2491 - "Entity (Community 2491)"
Cohesion: 1.00
Nodes (3): SapState.cs, SapState.cs, Perpetuum.Services.EventServices.EventMessages

### Community 2490 - "Entity (Community 2490)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Social, SocialState.cs, SocialState.cs

### Community 2479 - "Entity (Community 2479)"
Cohesion: 0.67
Nodes (3): PathMovement.cs, PathMovement(), if()

### Community 2486 - "Entity (Community 2486)"
Cohesion: 1.00
Nodes (3): BeamState.cs, BeamState.cs, Perpetuum.Zones.Beams

### Community 2484 - "Entity (Community 2484)"
Cohesion: 1.00
Nodes (3): CharacterSocialExtensions.cs, Perpetuum.Services.Social, CharacterSocialExtensions.cs

### Community 2487 - "Entity (Community 2487)"
Cohesion: 0.67
Nodes (3): NonPersistentArtifactGenerator.cs, if(), NonPersistentArtifactGenerator()

### Community 2488 - "Entity (Community 2488)"
Cohesion: 0.67
Nodes (3): CorporationRoleEx.cs, if(), return()

### Community 2481 - "Entity (Community 2481)"
Cohesion: 0.67
Nodes (3): ItemPacker.cs, Visit(), PackItem()

### Community 2480 - "Entity (Community 2480)"
Cohesion: 0.67
Nodes (3): StrongholdExitLocations.cs, GetAllInZone(), Perpetuum.Services.RiftSystem.StrongholdRifts

### Community 2482 - "Entity (Community 2482)"
Cohesion: 1.00
Nodes (3): SeasonScoringMode.cs, Perpetuum.Services.Seasons, SeasonScoringMode.cs

### Community 2453 - "Entity (Community 2453)"
Cohesion: 0.67
Nodes (3): CategoryFlagsHierarchy.cs, foreach(), SortChildren()

### Community 2451 - "Entity (Community 2451)"
Cohesion: 1.00
Nodes (3): ReadWriteRole.cs, ReadWriteRole.cs, Perpetuum.Zones.TerraformProjects

### Community 2462 - "Entity (Community 2462)"
Cohesion: 0.67
Nodes (3): Mapping.cs, if(), Mapping()

### Community 2459 - "Entity (Community 2459)"
Cohesion: 1.00
Nodes (3): PBSEventType.cs, PBSEventType.cs, Perpetuum.Zones.PBS

### Community 2460 - "Entity (Community 2460)"
Cohesion: 0.67
Nodes (3): ZoneEffect.cs, ZoneEffect(), Equals()

### Community 2450 - "Entity (Community 2450)"
Cohesion: 1.00
Nodes (3): Perpetuum.Units, UnitUpdateTypes.cs, UnitUpdateTypes.cs

### Community 2452 - "Entity (Community 2452)"
Cohesion: 1.00
Nodes (3): EquipmentSetThresholdRow.cs, Perpetuum.AdminTool.EquipmentSets, EquipmentSetThresholdRow.cs

### Community 2458 - "Entity (Community 2458)"
Cohesion: 1.00
Nodes (3): Open.Nat, Finalizer.cs, Finalizer.cs

### Community 2454 - "Entity (Community 2454)"
Cohesion: 1.00
Nodes (3): UpnpConstants.cs, Open.Nat.Upnp, UpnpConstants.cs

### Community 2455 - "Entity (Community 2455)"
Cohesion: 0.67
Nodes (3): OptionalPropertyExtensions.cs, foreach(), if()

### Community 2449 - "Entity (Community 2449)"
Cohesion: 0.67
Nodes (3): DecorDescription.cs, if(), Position()

### Community 2457 - "Entity (Community 2457)"
Cohesion: 0.67
Nodes (3): ModulePropertyModifiersReader.cs, foreach(), ModulePropertyModifiersReader()

### Community 2448 - "Entity (Community 2448)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.EquipmentSets, EquipmentSetRow.cs, EquipmentSetRow.cs

### Community 2461 - "Entity (Community 2461)"
Cohesion: 1.00
Nodes (3): UnitStateFlags.cs, UnitStateFlags.cs, Perpetuum.Units

### Community 2456 - "Entity (Community 2456)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Terrains.Materials, MaterialType.cs, MaterialType.cs

### Community 2725 - "Entity (Community 2725)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Scanning, MaterialProbeType.cs, MaterialProbeType.cs

### Community 2729 - "Entity (Community 2729)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones, ZoneExitType.cs, ZoneExitType.cs

### Community 2726 - "Entity (Community 2726)"
Cohesion: 1.00
Nodes (3): ZoneEnterType.cs, ZoneEnterType.cs, Perpetuum.Zones

### Community 2723 - "Entity (Community 2723)"
Cohesion: 1.00
Nodes (3): GroundType.cs, GroundType.cs, Perpetuum.Zones.Terrains

### Community 2727 - "Entity (Community 2727)"
Cohesion: 0.67
Nodes (3): ProductionEnablerNodes.cs, PBSResearchKitForgeEnablerNode, GetFacilityType()

### Community 2722 - "Entity (Community 2722)"
Cohesion: 1.00
Nodes (3): TerrainCondition.cs, TerrainCondition.cs, Perpetuum.Zones.Terrains

### Community 2724 - "Entity (Community 2724)"
Cohesion: 0.67
Nodes (3): ArmorProperty.cs, if(), ArmorProperty()

### Community 2728 - "Entity (Community 2728)"
Cohesion: 0.67
Nodes (3): PBSProductionFacilityNodeHelper.cs, PBSProductionFacilityNodeHelper(), if()

### Community 2721 - "Entity (Community 2721)"
Cohesion: 0.67
Nodes (3): TacticalRemoteControllerModule.cs, TacticalRemoteControllerModule(), AddProperty()

### Community 2720 - "Entity (Community 2720)"
Cohesion: 1.00
Nodes (3): PortMapper.cs, Open.Nat, PortMapper.cs

### Community 2719 - "Entity (Community 2719)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.Economy, EconomyPriceIndexBasketItem.cs, EconomyPriceIndexBasketItem.cs

### Community 2718 - "Entity (Community 2718)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Training, TrainingExitTeleportColumn.cs, TrainingExitTeleportColumn.cs

### Community 2717 - "Entity (Community 2717)"
Cohesion: 0.67
Nodes (3): ZoneExtensions.Unit.cs, foreach(), if()

### Community 2653 - "Entity (Community 2653)"
Cohesion: 0.67
Nodes (3): GeoScannerAmmo.cs, MiningProbeRangeProperty(), if()

### Community 2654 - "Entity (Community 2654)"
Cohesion: 1.00
Nodes (3): StabilityBonusType.cs, StabilityBonusType.cs, Perpetuum.Zones.Intrusion

### Community 2665 - "Entity (Community 2665)"
Cohesion: 0.67
Nodes (3): ClosestWalkablePositionFinder.cs, ClosestWalkablePositionFinder(), if()

### Community 2652 - "Entity (Community 2652)"
Cohesion: 0.67
Nodes (3): LandMineDeployer.cs, if(), LandMineDeployer()

### Community 2648 - "Entity (Community 2648)"
Cohesion: 1.00
Nodes (3): Faction.cs, Perpetuum.Zones.NpcSystem, Faction.cs

### Community 2660 - "Entity (Community 2660)"
Cohesion: 1.00
Nodes (3): PBSConnectionType.cs, PBSConnectionType.cs, Perpetuum.Zones.PBS.Connections

### Community 2667 - "Entity (Community 2667)"
Cohesion: 1.00
Nodes (3): SeasonActivityType.cs, Perpetuum.Services.Seasons, SeasonActivityType.cs

### Community 2649 - "Entity (Community 2649)"
Cohesion: 1.00
Nodes (3): LockType.cs, LockType.cs, Perpetuum.Zones.Locking

### Community 2666 - "Entity (Community 2666)"
Cohesion: 1.00
Nodes (3): Perpetuum.Converters, ConverterExtensions.cs, ConverterExtensions.cs

### Community 2664 - "Entity (Community 2664)"
Cohesion: 0.67
Nodes (3): TechTreePointsHandler.cs, if(), TechTreePointsHandler()

### Community 2663 - "Entity (Community 2663)"
Cohesion: 0.67
Nodes (3): StreamExtensions.cs, Perpetuum, CopyToPointer()

### Community 2662 - "Entity (Community 2662)"
Cohesion: 1.00
Nodes (3): TransportAssignmentEvent.cs, TransportAssignmentEvent.cs, Perpetuum.Services.MissionEngine.TransportAssignments

### Community 2659 - "Entity (Community 2659)"
Cohesion: 0.67
Nodes (3): ZoneArtifactReader.cs, if(), ZoneArtifactReader()

### Community 2668 - "Entity (Community 2668)"
Cohesion: 1.00
Nodes (3): Relic.cs, Relic.cs, Perpetuum.Services.Relics.Relics

### Community 2657 - "Entity (Community 2657)"
Cohesion: 0.67
Nodes (3): ArtifactScannerFactory.cs, foreach(), ArtifactScannerFactory()

### Community 2655 - "Entity (Community 2655)"
Cohesion: 1.00
Nodes (3): GridDistricts.cs, GridDistricts.cs, Perpetuum.Collections.Spatial

### Community 2651 - "Entity (Community 2651)"
Cohesion: 1.00
Nodes (3): TerraformDirection.cs, TerraformDirection.cs, Perpetuum.Zones.Locking.Locks

### Community 2650 - "Entity (Community 2650)"
Cohesion: 1.00
Nodes (3): LockState.cs, LockState.cs, Perpetuum.Zones.Locking

### Community 2656 - "Entity (Community 2656)"
Cohesion: 0.67
Nodes (3): ArtifactLootGenerator.cs, ArtifactLootGenerator(), if()

### Community 2661 - "Entity (Community 2661)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.TargettingStrategies, CombatPrimaryLockSelectionStrategy.cs, CombatPrimaryLockSelectionStrategy.cs

### Community 2658 - "Entity (Community 2658)"
Cohesion: 0.67
Nodes (3): LockValidator.cs, LockValidator(), if()

### Community 2607 - "Entity (Community 2607)"
Cohesion: 0.67
Nodes (3): FalloffProperty.cs, FalloffProperty(), if()

### Community 2593 - "Entity (Community 2593)"
Cohesion: 1.00
Nodes (3): AccountTransactionType.cs, Perpetuum.Accounting, AccountTransactionType.cs

### Community 2590 - "Entity (Community 2590)"
Cohesion: 0.67
Nodes (3): EntityIDGenerator.cs, GetNextID(), FixIDGenerator()

### Community 2595 - "Entity (Community 2595)"
Cohesion: 1.00
Nodes (3): PropertyModifierRow.cs, PropertyModifierRow.cs, Perpetuum.AdminTool.NewItem

### Community 2601 - "Entity (Community 2601)"
Cohesion: 0.67
Nodes (3): SeasonTierRow.cs, OnPropertyChanged(), if()

### Community 2605 - "Entity (Community 2605)"
Cohesion: 0.67
Nodes (3): ZoneSaveLayer.cs, SaveZoneLayers(), ZoneSaveLayer()

### Community 2603 - "Entity (Community 2603)"
Cohesion: 0.67
Nodes (3): ZoneSetBaseDetails.cs, ZoneSetBaseDetails(), if()

### Community 2596 - "Entity (Community 2596)"
Cohesion: 0.67
Nodes (3): TeleportConnectColumns.cs, ConnectColumns(), TeleportConnectColumns()

### Community 2599 - "Entity (Community 2599)"
Cohesion: 0.67
Nodes (3): Program.cs, Program, Perpetuum.ServerService2

### Community 2594 - "Entity (Community 2594)"
Cohesion: 1.00
Nodes (3): GenxyToken.cs, GenxyToken.cs, Perpetuum.GenXY

### Community 2600 - "Entity (Community 2600)"
Cohesion: 0.67
Nodes (3): SeasonChanges.cs, RawSqlChange(), BuildDeleteLeaderboardReward()

### Community 2592 - "Entity (Community 2592)"
Cohesion: 1.00
Nodes (3): NewStatRow.cs, Perpetuum.AdminTool.NewItem, NewStatRow.cs

### Community 2606 - "Entity (Community 2606)"
Cohesion: 1.00
Nodes (3): ResearchCostRow.cs, Perpetuum.AdminTool.NewItem, ResearchCostRow.cs

### Community 2589 - "Entity (Community 2589)"
Cohesion: 1.00
Nodes (3): WellKnownConstants.cs, Open.Nat.Utils, WellKnownConstants.cs

### Community 2591 - "Entity (Community 2591)"
Cohesion: 0.67
Nodes (3): MtProductHelper.cs, GetAllProducts(), MtProductHelper()

### Community 2597 - "Entity (Community 2597)"
Cohesion: 1.00
Nodes (3): Perpetuum.Accounting, AccountExtensionPenaltyType.cs, AccountExtensionPenaltyType.cs

### Community 2602 - "Entity (Community 2602)"
Cohesion: 1.00
Nodes (3): ApplyMode.cs, Perpetuum.AdminTool.Settings, ApplyMode.cs

### Community 2604 - "Entity (Community 2604)"
Cohesion: 0.67
Nodes (3): LanguageCatalog.cs, Perpetuum.AdminTool.Translations, NameOf()

### Community 2598 - "File (Community 2598)"
Cohesion: 0.67
Nodes (3): AssemblyInfo.cs, AssemblyInfo.cs, AssemblyInfo.cs

### Community 2553 - "Entity (Community 2553)"
Cohesion: 0.67
Nodes (3): TranslationsView.xaml.cs, RebuildColumns(), if()

### Community 2548 - "Entity (Community 2548)"
Cohesion: 0.67
Nodes (3): TeleportGetChannelList.cs, if(), TeleportGetChannelList()

### Community 2551 - "Entity (Community 2551)"
Cohesion: 1.00
Nodes (3): BeamType.cs, Perpetuum.ExportedTypes, BeamType.cs

### Community 2547 - "Entity (Community 2547)"
Cohesion: 0.67
Nodes (3): SparkChange.cs, if(), SparkChange()

### Community 2541 - "Entity (Community 2541)"
Cohesion: 0.67
Nodes (3): CorporationRemoveMember.cs, if(), CorporationRemoveMember()

### Community 2538 - "Entity (Community 2538)"
Cohesion: 0.67
Nodes (3): PBSGetNetwork.cs, foreach(), if()

### Community 2543 - "Entity (Community 2543)"
Cohesion: 0.67
Nodes (3): ExtensionGive.cs, if(), ExtensionGive()

### Community 2542 - "Entity (Community 2542)"
Cohesion: 0.67
Nodes (3): MovePlayer.cs, if(), MovePlayer()

### Community 2545 - "Entity (Community 2545)"
Cohesion: 0.67
Nodes (3): SetStanding.cs, if(), SetStanding()

### Community 2546 - "Entity (Community 2546)"
Cohesion: 0.67
Nodes (3): MarketCreateSellOrder.cs, if(), MarketCreateSellOrder()

### Community 2544 - "Entity (Community 2544)"
Cohesion: 0.67
Nodes (3): RemoveModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2540 - "Entity (Community 2540)"
Cohesion: 0.67
Nodes (3): CorporationSetInfo.cs, using(), if()

### Community 2550 - "Entity (Community 2550)"
Cohesion: 1.00
Nodes (3): CategoryFlags.cs, CategoryFlags.cs, Perpetuum.ExportedTypes

### Community 2539 - "Entity (Community 2539)"
Cohesion: 0.67
Nodes (3): ExtensionBuyForPoints.cs, if(), ExtensionBuyForPoints()

### Community 2552 - "Entity (Community 2552)"
Cohesion: 1.00
Nodes (3): AttributeFlags.cs, AttributeFlags.cs, Perpetuum.ExportedTypes

### Community 2549 - "Entity (Community 2549)"
Cohesion: 0.67
Nodes (3): EquipModule.cs, Perpetuum.RequestHandlers.Zone.Containers, DoChange()

### Community 2524 - "Entity (Community 2524)"
Cohesion: 0.67
Nodes (3): EnergyTransfererModule.cs, EnergyTransfererModule(), if()

### Community 2537 - "Entity (Community 2537)"
Cohesion: 0.67
Nodes (3): GangInviteReply.cs, if(), GangInviteReply()

### Community 2527 - "Entity (Community 2527)"
Cohesion: 1.00
Nodes (3): SlotFlags.cs, Perpetuum.Modules, SlotFlags.cs

### Community 2523 - "Entity (Community 2523)"
Cohesion: 1.00
Nodes (3): CalibrationProgramBase.cs, CalibrationProgramBase.cs, Perpetuum.Services.ProductionEngine.CalibrationPrograms

### Community 2525 - "Entity (Community 2525)"
Cohesion: 1.00
Nodes (3): PresetCorporationRoles.cs, Perpetuum.Groups.Corporations, PresetCorporationRoles.cs

### Community 2533 - "Entity (Community 2533)"
Cohesion: 0.67
Nodes (3): MarketAvailableItems.cs, if(), MarketAvailableItems()

### Community 2531 - "Entity (Community 2531)"
Cohesion: 0.67
Nodes (3): NPCCheckCondition.cs, if(), foreach()

### Community 2529 - "Entity (Community 2529)"
Cohesion: 1.00
Nodes (3): AggregateFormula.cs, Perpetuum.ExportedTypes, AggregateFormula.cs

### Community 2530 - "Entity (Community 2530)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PreMadeChatMessageNames.cs, PreMadeChatMessageNames.cs

### Community 2535 - "Entity (Community 2535)"
Cohesion: 0.67
Nodes (3): CorporationSetMemberRole.cs, if(), CorporationSetMemberRole()

### Community 2532 - "Entity (Community 2532)"
Cohesion: 1.00
Nodes (3): Stubs.cs, Stubs.cs, Perpetuum

### Community 2528 - "Entity (Community 2528)"
Cohesion: 0.67
Nodes (3): ExtensionReaderExtensions.cs, if(), foreach()

### Community 2526 - "Entity (Community 2526)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations.Loggers, CorporationLogType.cs, CorporationLogType.cs

### Community 2536 - "Entity (Community 2536)"
Cohesion: 0.67
Nodes (3): GetItemSummary.cs, foreach(), if()

### Community 2534 - "Entity (Community 2534)"
Cohesion: 0.67
Nodes (3): SetIntrusionSiteMessage.cs, if(), SetIntrusionSiteMessage()

### Community 2716 - "Entity (Community 2716)"
Cohesion: 0.67
Nodes (3): BasicPanelViewModel.cs, if(), OnPropertyChanged()

### Community 2699 - "Entity (Community 2699)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.IndustrialTargetsManagement, IndustrialValueType.cs, IndustrialValueType.cs

### Community 2705 - "Entity (Community 2705)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TechTreeGroup.cs, TechTreeGroup.cs

### Community 2695 - "Entity (Community 2695)"
Cohesion: 0.67
Nodes (3): StaticExpiringFlock.cs, StaticExpiringFlock(), if()

### Community 2712 - "Entity (Community 2712)"
Cohesion: 1.00
Nodes (3): Open.Nat.Enums, ProtocolType.cs, ProtocolType.cs

### Community 2715 - "Entity (Community 2715)"
Cohesion: 0.67
Nodes (3): DreadnoughtModule.cs, DreadnoughtModule(), AddProperty()

### Community 2698 - "Entity (Community 2698)"
Cohesion: 1.00
Nodes (3): ThreatType.cs, ThreatType.cs, Perpetuum.Zones.NpcSystem.ThreatManaging

### Community 2696 - "Entity (Community 2696)"
Cohesion: 1.00
Nodes (3): NpcTemplateType.cs, Perpetuum.Zones.NpcSystem, NpcTemplateType.cs

### Community 2707 - "Entity (Community 2707)"
Cohesion: 1.00
Nodes (3): Perpetuum.ExportedTypes, TierType.cs, TierType.cs

### Community 2708 - "Entity (Community 2708)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.Intrusion, IntrusionEvents.cs, IntrusionEvents.cs

### Community 2709 - "Entity (Community 2709)"
Cohesion: 1.00
Nodes (3): AccessLevel.cs, AccessLevel.cs, Perpetuum

### Community 2700 - "Entity (Community 2700)"
Cohesion: 0.67
Nodes (3): RobotTemplateRelationsViewModel.cs, if(), foreach()

### Community 2704 - "Entity (Community 2704)"
Cohesion: 1.00
Nodes (3): AccessRoles.cs, Perpetuum, AccessRoles.cs

### Community 2694 - "Entity (Community 2694)"
Cohesion: 0.67
Nodes (3): StaticSpawnState.cs, if(), StaticSpawnState()

### Community 2702 - "Entity (Community 2702)"
Cohesion: 0.67
Nodes (3): RemoteSpawningFlock.cs, RemoteSpawningFlock(), if()

### Community 2701 - "Entity (Community 2701)"
Cohesion: 0.67
Nodes (3): RoamingFlock.cs, RoamingFlock(), if()

### Community 2703 - "Entity (Community 2703)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem.AI.Behaviors, BehaviorType.cs, BehaviorType.cs

### Community 2706 - "Entity (Community 2706)"
Cohesion: 1.00
Nodes (3): TechTreePointType.cs, Perpetuum.ExportedTypes, TechTreePointType.cs

### Community 2710 - "Entity (Community 2710)"
Cohesion: 0.67
Nodes (3): PresencesViewModel.cs, if(), foreach()

### Community 2711 - "Entity (Community 2711)"
Cohesion: 0.67
Nodes (3): SqlScriptBuilder.cs, if(), BuildFileName()

### Community 2697 - "Entity (Community 2697)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.NpcSystem, NpcSpecialType.cs, NpcSpecialType.cs

### Community 2713 - "Entity (Community 2713)"
Cohesion: 1.00
Nodes (3): BasicPanelMode.cs, BasicPanelMode.cs, Perpetuum.AdminTool.NewItem

### Community 2693 - "Entity (Community 2693)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.NewRobot, NewBonusRow.cs, NewBonusRow.cs

### Community 2714 - "Entity (Community 2714)"
Cohesion: 1.00
Nodes (3): Open.Nat.Pmp, PmpConstants.cs, PmpConstants.cs

### Community 2626 - "Entity (Community 2626)"
Cohesion: 1.00
Nodes (3): GenxyVersion.cs, GenxyVersion.cs, Perpetuum.Common

### Community 2617 - "Entity (Community 2617)"
Cohesion: 1.00
Nodes (3): DefinitionNames.cs, DefinitionNames.cs, Perpetuum.ExportedTypes

### Community 2614 - "Entity (Community 2614)"
Cohesion: 0.67
Nodes (3): MobileTeleportDeployer.cs, return(), MobileTeleportDeployer()

### Community 2616 - "Entity (Community 2616)"
Cohesion: 0.67
Nodes (3): ZonePositionFinder.cs, Perpetuum.Zones.Finders, ZonePositionFinder()

### Community 2621 - "Entity (Community 2621)"
Cohesion: 1.00
Nodes (3): ArtifactReadMode.cs, Perpetuum.Zones.Artifacts.Repositories, ArtifactReadMode.cs

### Community 2618 - "Entity (Community 2618)"
Cohesion: 1.00
Nodes (3): EffectCategory.cs, EffectCategory.cs, Perpetuum.ExportedTypes

### Community 2609 - "Entity (Community 2609)"
Cohesion: 1.00
Nodes (3): EntityDbState.cs, Perpetuum.EntityFramework, EntityDbState.cs

### Community 2623 - "Entity (Community 2623)"
Cohesion: 0.67
Nodes (3): Issue039InsuranceTransactionTests.cs, InvokeRefresh(), Issue039InsuranceTransactionTests()

### Community 2611 - "Entity (Community 2611)"
Cohesion: 1.00
Nodes (3): LayerType.cs, LayerType.cs, Perpetuum.Zones.Terrains

### Community 2620 - "Entity (Community 2620)"
Cohesion: 0.67
Nodes (3): CorporationDescription.cs, if(), Get()

### Community 2624 - "Entity (Community 2624)"
Cohesion: 1.00
Nodes (3): AccountState.cs, AccountState.cs, Perpetuum.Accounting

### Community 2622 - "Entity (Community 2622)"
Cohesion: 0.67
Nodes (3): MathHelper.cs, if(), NormalizeDirection()

### Community 2610 - "Entity (Community 2610)"
Cohesion: 1.00
Nodes (3): PlantType.cs, PlantType.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2613 - "Entity (Community 2613)"
Cohesion: 0.67
Nodes (3): ReimburseItem.cs, ReimburseItemRequestHandler(), LogReimbursement()

### Community 2619 - "Entity (Community 2619)"
Cohesion: 1.00
Nodes (3): AggregateField.cs, Perpetuum.ExportedTypes, AggregateField.cs

### Community 2615 - "Entity (Community 2615)"
Cohesion: 1.00
Nodes (3): Perpetuum.Zones.RemoteControl, TurretType.cs, TurretType.cs

### Community 2625 - "Entity (Community 2625)"
Cohesion: 0.67
Nodes (3): SignInRequestHandler.cs, if(), PerpetuumException()

### Community 2608 - "Entity (Community 2608)"
Cohesion: 1.00
Nodes (3): CorporationBulletinEvent.cs, CorporationBulletinEvent.cs, Perpetuum.Groups.Corporations

### Community 2612 - "Entity (Community 2612)"
Cohesion: 0.67
Nodes (3): ZoneFixPBS.cs, if(), foreach()

### Community 2506 - "Entity (Community 2506)"
Cohesion: 1.00
Nodes (3): AddPresenceRowViewModel.cs, AddPresenceRowViewModel.cs, Perpetuum.AdminTool.ViewModels

### Community 2499 - "Entity (Community 2499)"
Cohesion: 0.67
Nodes (3): EnergyNeutralizerModule.cs, EnergyNeutralizerModule(), if()

### Community 2503 - "Entity (Community 2503)"
Cohesion: 0.67
Nodes (3): MiningAmountModifierProperty.cs, AddEffectModifier(), MiningAmountModifierProperty()

### Community 2493 - "Entity (Community 2493)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, NpcState.cs, NpcState.cs

### Community 2504 - "Entity (Community 2504)"
Cohesion: 0.67
Nodes (3): PBSActiveObject.cs, return(), if()

### Community 2500 - "Entity (Community 2500)"
Cohesion: 1.00
Nodes (3): Perpetuum, MessageConstants.cs, MessageConstants.cs

### Community 2497 - "Entity (Community 2497)"
Cohesion: 0.67
Nodes (3): MineralNodeGeneratorBase.cs, if(), foreach()

### Community 2502 - "Entity (Community 2502)"
Cohesion: 1.00
Nodes (3): PBSDockingBaseVisibility.cs, PBSDockingBaseVisibility.cs, Perpetuum.Zones.PBS

### Community 2496 - "Entity (Community 2496)"
Cohesion: 1.00
Nodes (3): Perpetuum.Groups.Corporations, CorporationDocumentType.cs, CorporationDocumentType.cs

### Community 2495 - "Entity (Community 2495)"
Cohesion: 1.00
Nodes (3): LogType.cs, Perpetuum.Services.TechTree, LogType.cs

### Community 2505 - "Entity (Community 2505)"
Cohesion: 1.00
Nodes (3): Perpetuum.AdminTool.ViewModels, AddKeyViewModel.cs, AddKeyViewModel.cs

### Community 2494 - "Entity (Community 2494)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.Channels, PresetChannelRoles.cs, PresetChannelRoles.cs

### Community 2492 - "Entity (Community 2492)"
Cohesion: 1.00
Nodes (3): Perpetuum.Services.EventServices.EventMessages, PinSlot.cs, PinSlot.cs

### Community 2498 - "Entity (Community 2498)"
Cohesion: 1.00
Nodes (3): PlantScannerMode.cs, PlantScannerMode.cs, Perpetuum.Zones.Terrains.Materials.Plants

### Community 2501 - "Entity (Community 2501)"
Cohesion: 1.00
Nodes (3): PBSLogType.cs, Perpetuum.Zones.PBS, PBSLogType.cs

### Community 2739 - "Entity (Community 2739)"
Cohesion: 1.00
Nodes (2): YellowPagesSearch.cs, if()

### Community 2742 - "Entity (Community 2742)"
Cohesion: 1.00
Nodes (2): Perpetuum.Log, LogType.cs

### Community 2732 - "Entity (Community 2732)"
Cohesion: 1.00
Nodes (2): LanguageCatalog.cs, LanguageInfo()

### Community 2736 - "Entity (Community 2736)"
Cohesion: 1.00
Nodes (2): StrongholdExitLocations.cs, StrongholdRiftLocation()

### Community 2731 - "Entity (Community 2731)"
Cohesion: 1.00
Nodes (2): AddSetMemberViewModel.cs, if()

### Community 2734 - "Entity (Community 2734)"
Cohesion: 1.00
Nodes (2): ZonePositionFinder.cs, Find()

### Community 2738 - "Entity (Community 2738)"
Cohesion: 1.00
Nodes (2): PBSCheckDeployment.cs, if()

### Community 2740 - "Entity (Community 2740)"
Cohesion: 1.00
Nodes (2): Terrain.cs, AddLayer()

### Community 2743 - "Entity (Community 2743)"
Cohesion: 1.00
Nodes (2): ProducerConsumerCollectionExtensions.cs, while()

### Community 2744 - "Entity (Community 2744)"
Cohesion: 1.00
Nodes (2): RiftsModule.cs, if()

### Community 2735 - "Entity (Community 2735)"
Cohesion: 1.00
Nodes (2): ExcavatorModule.cs, AddProperty()

### Community 2741 - "Entity (Community 2741)"
Cohesion: 1.00
Nodes (2): GameRootEnvironment.cs, if()

### Community 2745 - "Entity (Community 2745)"
Cohesion: 1.00
Nodes (2): MissionStructureHelpers.cs, Visit()

### Community 2746 - "Entity (Community 2746)"
Cohesion: 1.00
Nodes (2): PBSGetTerritories.cs, if()

### Community 2737 - "Entity (Community 2737)"
Cohesion: 1.00
Nodes (2): SupportModuleActivator.cs, if()

### Community 2730 - "Entity (Community 2730)"
Cohesion: 1.00
Nodes (2): MappingException.cs, MappingException()

### Community 2733 - "Entity (Community 2733)"
Cohesion: 1.00
Nodes (2): EntitiesView.xaml.cs, if()

## Suggested Questions
_Not enough signal to generate questions. The graph has no ambiguous edges, no bridge nodes, and all communities are well-connected._

## Knowledge Gaps
- **2 isolated node(s):** `AssemblyInfo.cs`, `AssemblyInfo.cs`
  These have ≤1 connection - possible missing edges or undocumented components.

