# MySQL for schema below:

```
USE michaelsdb;
CREATE TABLE users (
	name  VARCHAR(16) NOT NULL,
	password  VARCHAR(16) NOT NULL,
	email     VARCHAR(64) NOT NULL,
	isAdmin   BOOL NOT NULL DEFAULT 0,
	PRIMARY KEY (name)
);

CREATE TABLE sports (
	name             VARCHAR(32) NOT NULL, //longest illini sport name: "Wheelchair basketball" so 32 char
	seasonStartDate  DATE,
	seasonEndDate    DATE,
	PRIMARY KEY (name)
);

CREATE TABLE athletes (
	id            INT NOT NULL AUTO_INCREMENT,
	firstName     VARCHAR(16) NOT NULL,
	lastName      VARCHAR(32) NOT NULL,
	picture       VARCHAR(128),
	hometown      VARCHAR(128),
	yearClass     VARCHAR(8),
	sportName     VARCHAR(32) NOT NULL,
	jerseyNumber  INT,
	PRIMARY KEY (id),
	FOREIGN KEY (sportName) REFERENCES sports(name)
);

CREATE TABLE events (
	name   VARCHAR(32) NOT NULL,
	date   DATE NOT NULL,
	time   TIME NOT NULL,
	place  VARCHAR(32) NOT NULL,
	CONSTRAINT pk_event PRIMARY KEY (name,date,time,place)
);

CREATE TABLE stats (
	name       VARCHAR(32) NOT NULL,
	role       VARCHAR(32), 
	sportName  VARCHAR(32),
	PRIMARY KEY (name), 
	FOREIGN KEY (sportName) REFERENCES sports(name)
 );

CREATE TABLE Teams (
	name                 VARCHAR(128) NOT NULL, 
	wins                 INT DEFAULT 0, 
	username             VARCHAR(16) NOT NULL, 
	tournamentStartDate  DATE NOT NULL, 
	tournamentEndDate    DATE NOT NULL, 
	tournamentName       VARCHAR(128) NOT NULL, 
	CONSTRAINT pk_teams PRIMARY KEY (name, username, tournamentStartDate, tournamentEndDate, tournamentName)
);

//ID for shorter key?
CREATE TABLE Tournaments (
	Name       VARCHAR(20),
	StartDate  DATE,
	EndDate    DATE,
	TeamSize   INT,
	TeamCount  INT,
	Username   VARCHAR(16),
	PRIMARY KEY (Name, StartDate, EndDate),
	FOREIGN KEY (Username) REFERENCES Users(name)
);

CREATE TABLE Teams (name VARCHAR(128) NOT NULL, wins INT DEFAULT 0, username VARCHAR(16) NOT NULL, tournamentStartDate DATE NOT NULL, tournamentEndDate DATE NOT NULL, tournamentName VARCHAR(128) NOT NULL, CONSTRAINT pk_teams PRIMARY KEY (name, username, tournamentStartDate, tournamentEndDate, tournamentName) );
//we have ID, do we need all the others in key?
CREATE TABLE TeamRoster (
	ID                   INT,
	TeamName             VARCHAR(20),
	TournamentName       VARCHAR(20),
	TournamentStartDate  DATE,
	TournamentEndDate    DATE,
	Sport                VARCHAR(25),
	PRIMARY KEY (ID, TeamName, TournamentName, TournamentStartDate, TournamentEndDate, Sport)
);



//id for shorter key?
//what should scoremetric be
CREATE TABLE AthletePerformanceInEvent(
	AthleteID    INT
	AthleteName  VARCHAR(20)
	Date         DATE
	Time         TIME
	Place        VARCHAR(20)
	ScoreMetric  ?
	PRIMARY KEY (AthleteID, AthleteName, Date, Time, Place)
);

//id for shorter key?
//should weight be INT?
CREATE TABLE TournamentPerformanceScoring(
	TournamentStartDate  DATE
	TournamentEndDate    DATE
	TournamentName       VARCHAR(20)
	StatName             VARCHAR(20)
	StatWeight           INT?
	PRIMARY KEY (TournamentStartDate, TournamentEndDate, TournamentName, StatName)
);

INSERT INTO Users (name, password, email) VALUES ('derekf2', 'derekf2', 'derekf2@illinois.edu'), ('gryk2', 'gryk2', 'gryk2@illinois.edu'), ('liacopo2', 'liacopo2', 'liacopo2@illinois.edu'), ('mwalsh34', 'mwalsh34', 'mwalsh34@illinois.edu');
INSERT INTO Sports (name, seasonStartDate, seasonEndDate) VALUES ('bb', '17/2/3', '17/3/24');
INSERT INTO Athletes (firstName, lastName, sportName) VALUES ("Michael", "Jordan", "bb");
INSERT INTO Events (name, date, time, place) VALUES ('game1','27/2/17','14:00:00','State Farm Arena');
INSERT INTO Stats (name, sportName) VALUES ('rebounds', 'bb'),('field goals','bb');
INSERT INTO Tournaments (name, startDate, endDate, username) VALUES ('WinnerTakeAll',startDate
INSERT INTO Teams (name, username, tournamentStartDate, tournamentEndDate, tournamentName) VALUES ('MichaelsBest','gryk2','17/2/28','17/3/6','WinnerTakeAll');
```

# From The Michaels course wiki, 2/26/17

Sports(Name, SeasonStartDate, SeasonEndDate)

            Name → SeasonStartDate, SeasonEndDate

Event(Name, Date, Time, Place)

Stat(Name, Role, SportName)

            Name, SportName → Role

Athletes(ID, Hometown, Name, Picture, Year/Class, Sport, JerseyNumber)

            ID → Hometown, Name, Picture, Year/Class

Teams(Name, Wins, Username, TournamentStartDate, TournamentEndDate, TournamentName)

            Name, Username, TournamentStartDate, TournamentEndDate, TournamentName → Wins

TeamRoster(ID, TeamName, TournamentName, TournamentStartDate, TournamentEndDate, Sport)

Tournaments(Name, StartDate, EndDate, TeamSize, TeamCount, Username)

            Name, StartDate, EndDate → TeamSize, TeamCount, Username

Users(Username, Password, Email, isAdmin)

            Username → Password, Email, isAdmin

AthletePerformanceInEvent(AthleteID, AthleteName, Date, Time, Place, ScoreMetric)

            AthleteID, AthleteName, Date, Time, Place → ScoreMetric

TournamentPerformanceScoring(TournamentStartDate,TournamentEndDate,TournamentName,StatName,StatWeight)

            TournamentStartDate,TournamentEndDate,TournamentName,StatName → StatWeight


# Gryk Proposal

Users(<u>Username</u>, Password, Email)

Tournaments(<u>ID</u>, Name, StartDate, EndDate, TeamSize, TeamCount, Administrator)

Teams(<u>Name</u>, Wins, Founder, TournamentID)

Athletes(<u>ID</u>, Name, Picture, Year/Class, Hometown, Sport, JerseyNumber)

TeamRoster(<u>TeamID</u>, <u>AthleteID</u>)

Sports(<u>Name</u>, SeasonStartDate, SeasonEndDate)

Events(<u>ID</u>, Date, Time, Location, Sport)

StatisticalMetric(<u>Name</u>, Role, Sport)

Performance(<u>ID</u>, EventID, AthleteId, MetricID)