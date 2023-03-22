# Documentation (Draft)

## Interfaces

## `TriviaGameData`
The data a game holds.

Includes: [GuildMember](https://discord.js.org/#/docs/main/stable/class/GuildMember), [Collection](https://discord.js.org/#/docs/collection/main/class/Collection), [Snowflake](https://discord.com/developers/docs/reference#snowflakes), [TriviaPlayer](#triviaplayer)
```ts
interface TriviaGameData {
  hostMember: GuildMember;
  players: Collection<Snowflake, TriviaPlayer>;
}
```

## `ResultPlayerData`
An entry of player data once the match ends.

Includes: [Snowflake](https://discord.com/developers/docs/reference#snowflakes)
```ts
interface ResultPlayerData {
  id: Snowflake;
  points: number;
}
```

## `TriviaGameResultData`
The data of a game once the match ends.

Includes: [Snowflake](https://discord.com/developers/docs/reference#snowflakes), [ResultPlayerData](#resultplayerdata)
```ts
interface TriviaGameResultData {
  hostMemberId: Snowflake;
  players: ResultPlayerData[];
}
```

## `TriviaGameOptions`
The configuration for a game.

Includes: [CategoryResolvable](https://github.com/Elitezen/easy-trivia/wiki/Documentation#CategoryResolvable), [QuestionDifficulty](https://github.com/Elitezen/easy-trivia/wiki/Documentation#QuestionDifficulty), [QuestionType](https://github.com/Elitezen/easy-trivia/wiki/Documentation#questiontype)
```ts
interface TriviaGameOptions {
  minimumPlayerCount: number;
  maximumPlayerCount: number;
  timePerQuestion: number;
  triviaCategory: CategoryResolvable | null;
  questionAmount: number;
  questionDifficulty: QuestionDifficulty | null;
  questionType: QuestionType | null;
  queueTime: number;
  minimumPoints: number;
  maximumPoints: number;
  timeBetweenRounds: number
}
```

### `TriviaManagerOptions`
A manager's configuration

Includes: [ColorResolvable](https://discord.js.org/#/docs/main/stable/typedef/ColorResolvable)

*theme: The color to set for embeds.*
```ts
interface TriviaManagerOptions {
  theme?: ColorResolvable;
  showAnswers?: boolean;
}
```

## `TriviaPlayer`
A player of a game

Extends: [GuildMember](https://discord.js.org/#/docs/main/stable/class/GuildMember)
```ts
interface TriviaPlayer extends GuildMember {
  points: number;
  hasAnswered: boolean;
  isCorrect: boolean;
  correctAnswerStreak: number;
}
```