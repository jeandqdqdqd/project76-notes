---
type: "classe"
role: "Base de toutes les fiches du jeu (arme, PNJ, quête...), avec un identifiant (FormID)"
parent: "BaseFormComponent"
structure: "Oui"
categorie: "TES"
vtable: "0x145EC0278"
---
# TESForm

Système : [[Fiches du jeu]] · Catégorie : [[Classes - TES]]

Base de toutes les fiches du jeu (arme, PNJ, quête...), avec un identifiant (FormID)

- Vtable IDA : `0x145EC0278`
- Vtable Cheat Engine : `Project76Profile.exe+5EC0278`
- Fonctions dans la vtable : environ 90
- Sûreté de l’explication : Écrit à la main

## Famille

- Parent : [[BaseFormComponent]]
- Tous les parents : [[BaseFormComponent]]
- Enfants (111) : [[ActorValueInfo]], [[BGSAimAssistModel]], [[BGSAimAssistPoseData]], [[BGSAimModel]], [[BGSAssociationType]], [[BGSAttractionRule]], [[BGSAudioEffectChain]], [[BGSAvatar]], [[BGSBodyPartData]], [[BGSCameraPath]], [[BGSCameraShot]], [[BGSChallenge]], [[BGSChallengePassRewardData]], [[BGSCollisionLayer]], [[BGSColorForm]], [[BGSConditionForm]], [[BGSConstructibleObject]], [[BGSCurveTableForm]], [[BGSDailyContentGroup]], [[BGSDamageType]], [[BGSDebris]], [[BGSDefaultObject]], [[BGSDefaultObjectManager]], [[BGSDialogueBranch]], [[BGSEmoteCategory]], [[BGSEntitlement]], [[BGSEquipSlot]], [[BGSEventPlaylist]], [[BGSEventQuestWidget]], [[BGSFootstep]], [[BGSFootstepSet]], [[BGSGameplayReward]], [[BGSGroundCover]], [[BGSHeadPart]], [[BGSImpactData]], [[BGSImpactDataSet]], [[BGSInstanceNamingRules]], [[BGSKeyword]], [[BGSLensFlare]], [[BGSLevPerkCard]], [[BGSLightingTemplate]], [[BGSListForm]], [[BGSLocation]], [[BGSMaterialObject]], [[BGSMaterialSwap]], [[BGSMaterialType]], [[BGSMenuIcon]], [[BGSMessage]], [[BGSMod.Attachment.Mod|BGSMod::Attachment::Mod]], [[BGSModelSwap]], [[BGSMovementType]], [[BGSMusicTrackFormWrapper]], [[BGSMusicType]], [[BGSObjectVisibilityManager]], [[BGSOutfit]], [[BGSPerk]], [[BGSPerkCard]], [[BGSPhotoModeFeature]], [[BGSQuestModule]], [[BGSReferenceEffect]], [[BGSReferenceGroup]], [[BGSRelationship]], [[BGSResource]], [[BGSReverbParameters]], [[BGSScene]], [[BGSShaderParticleGeometryData]], [[BGSSnapTemplate]], [[BGSSoundCategory]], [[BGSSoundCategorySnapshot]], [[BGSSoundDescriptorForm]], [[BGSSoundKeywordMapping]], [[BGSSoundOutput]], [[BGSSoundTagSet]], [[BGSSpellThresholdData]], [[BGSStoryManagerTreeForm]], [[BGSTransform]], [[BGSVoiceType]], [[BGSVolumetricLighting]], [[BGSWorkshopPermissions]], [[BGSZoomData]], [[EffectSetting]], [[NavMesh]], [[NavMeshInfoMap]], [[NavMeshObstacleCoverManager]], [[Script]], [[TESClass]], [[TESClimate]], [[TESCombatStyle]], [[TESEffectShader]], [[TESEyes]], [[TESFaction]], [[TESGlobal]], [[TESIdleForm]], [[TESImageSpace]], [[TESImageSpaceModifier]], [[TESLandTexture]], [[TESLoadScreen]], [[TESObject]], [[TESObjectANIO]], [[TESObjectCELL]], [[TESObjectREFR]], [[TESPackage]], [[TESRace]], [[TESRegion]], [[TESShout]], [[TESTopic]], [[TESTopicInfo]], [[TESWaterForm]], [[TESWeather]], [[TESWordOfPower]], [[TESWorldSpace]]

## Structure

Adresse de l’objet + décalage = adresse de la donnée.

| Décalage | Type | Nom | À quoi ça sert | Nom sûr ? |
|---|---|---|---|---|
| `+0x0` | Pointeur | Vtable | Dit quelle est la classe de l'objet | Sûr |
| `+0x18` | UInt32 | Options (flags) | 0x20 = supprimé, 0x800 = désactivé ou caché | Sûr |
| `+0x20` | UInt32 | FormID | Identifiant de la fiche. Ton personnage : 14 | Sûr |
| `+0x26` | UInt8 | Type de fiche | 0x39 = arme, 0x53 = personnage dans le monde | Sûr |
