### Table One: User Data
columns: id, Email, Username, password, teacherAccount, coachAccount

### Table Two: LessonTemplates
columns: id, lessonTemplateString, users_id

### Table three: LessonPlans
columns: id ,name ,dateTaught, lessonDataString, fileName, teacherReflectionString, coachCommentString, users_id

### Table four: Goals
columns: id , componentId, name, goalDataString, goalReflectionString, coachCommentString, users_id

### Table five: CoachGroup
columns: id, code, teacherIdsArray, users_id

### Table six: CoachTemplate
columns: id, name, reflectionDataString, users_id

### Table seven: Reflections
columns: id, date, CoachTemplate_id , reflectionDataString, users_id