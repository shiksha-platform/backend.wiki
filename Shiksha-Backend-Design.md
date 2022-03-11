The Shiksha backend is a suite of REST APIs implemented using nodejs. The backend APIs conform to the schemas defined as part of the Shiksha Ecosystem. While the request and response of the APIs is pre-defined, deployers can use "adapters" to connect these APIs to their existing data sources which may be either databases or another application that provides APIs.

The image below demonstrates how an adopter may write an attendance adapter.

![Shiksha Backend drawio](https://user-images.githubusercontent.com/429363/157816457-d6bb4935-40f5-4cee-a328-0a6bbb803456.svg)

The below is the folder structure of the backend app
```
/apis
/apis/studentApis.ts
/apis/teacherApis.ts
/apis/attendanceApis.ts
..
..

/interfaces
/interfaces/entities/IStudent.ts
/interfaces/entities/ITeacher.ts
/interfaces/entities/IAttendance.ts
/interfaces/adapter/IStudentAdapter.ts
/interfaces/adapter/ITeacherAdapter.ts
/interfaces/adapter/IAttendanceAdapter.ts
..
..

/exceptions
/exceptions/ValidationException.ts
/exceptions/GeneralException.ts
..
..

/adapters/
/adapters/default
/adapters/default/studentAdapter.ts
/adapters/default/teacherAdapter.ts
/adapters/default/attendanceAdapter.ts
```