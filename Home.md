## Studies application services

- Protocol manager: `dk.cachet.carp.studies.ProtocolManager`
- Study manager: `dk.cachet.carp.studies.StudyManager`

### Protocol manager endpoints

- `+add( protocol: StudyProtocol )`
- `+update( protocol: StudyProtocol, [versionTag: String = "<date>"] )`
- `+getBy( owner: UserId, protocolName: String, [versionTag: String] ): StudyProtocol`
- `+getAllFor( owner: UserId ): List<StudyProtocol>`
- `+getVersionHistoryFor( owner, UserId, protocolName: String ): List<ProtocolVersion>`

### Study manager endpoints

- `getStudyStatus`
- `isParticipantInStudy`
- `isResearcherInStudy`
- `getConsent`
- `signConsent`
- `isDataUploadAllowed`
- `addStudy`
- `getStudy`
- `addResearcher`
- `removeResearcher`
- `addParticipant`
- `removeParticipant`
- `pauseStudy`, `endStudy`, `startStudy`, `archiveStudy`

![](http://people.compute.dtu.dk/jakba/pub/misc/s_endpoints.png)

## Domain Model

TODO: Include class diagram of domain objects and copy descriptions.

- `Protocol`: defines devices, tasks and triggers which collect data.
- `Study`: initiates a `Protocol` for multiple participants and takes care of consent.

![](http://people.compute.dtu.dk/jakba/pub/misc/studies.png)

## Life Cycle of a Study

![](http://people.compute.dtu.dk/jakba/pub/misc/s_status.png)
