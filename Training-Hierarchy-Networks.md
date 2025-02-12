# Pandora Config

```
    <algorithm type = "LArMLPNeutrinoHierarchy">
       <NeutrinoPfoListName>NeutrinoParticles3D</NeutrinoPfoListName>
       <PfoListNames>TrackParticles3D ShowerParticles3D</PfoListNames>
       <TrainingMode>true</TrainingMode>
       <tool type = "LArMLPCheatHierarchy" description = "MLPCheatHierarchyTool"/>
       <tool type = "LArMLPPrimaryHierarchy" description = "MLPPrimaryHierarchyTool">
         <Normalise>false</Normalise>
         <TrainingMode>true</TrainingMode>
       </tool>
       <tool type = "LArMLPLaterTierHierarchy" description = "MLPLaterTierHierarchyTool">
         <Normalise>false</Normalise>
         <TrainingMode>true</TrainingMode>
       </tool>
    </algorithm>
```

- It's important that we do not normalise the MLP hierarchy variables.
- Run Pandora on numu, nue and nutau flavour swap files.
- Hadd outcome.

