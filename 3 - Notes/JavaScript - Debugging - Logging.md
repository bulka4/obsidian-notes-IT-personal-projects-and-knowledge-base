Tags: [[_JavaScript]] [[__Programming_languages]]
#JavaScript #ProgrammingLanguages 

# Introduction
For logging, we can use a custom code like below.

Usage:
```javascript
import { logger } from "./logger";

logger.trace("values of variables: x: {}, y: {}", x, y)
logger.debug("message")
logger.info("message")
logger.warn("message")
logger.error("message")
```

Which logs are displayed is controlled by the `VITE_LOG_LEVEL` variable in the .env file. Possible values: "TRACE" | "DEBUG" | "INFO" | "WARN" | "ERROR" | "OFF"

Code:
```javascript
type LogLevel = "TRACE" | "DEBUG" | "INFO" | "WARN" | "ERROR" | "OFF";

const levels: Record<LogLevel, number> = {
    TRACE: 0,
    DEBUG: 1,
    INFO: 2,
    WARN: 3,
    ERROR: 4,
    OFF: 5
};

const currentLevel = (import.meta.env.VITE_LOG_LEVEL || "INFO") as LogLevel;

function log(level: LogLevel, message: string, ...args: unknown[]) {
    if (levels[level] < levels[currentLevel]) {
        return;
    }

    let argIndex = 0;

    // replace `{}` in the `message` with values of variables from `args`
    const formattedMessage = message.replace(/\{\}/g, () => {
        if (argIndex >= args.length) {
            return "{}";
        }

        const value = args[argIndex++];
        return String(value);
    });

    const timestamp = new Date().toISOString();
    const output = `[${timestamp}] ${level} ${formattedMessage}`;

    switch (level) {
        case "TRACE":
            console.trace(output);
            break;
        case "DEBUG":
            console.debug(output);
            break;
        case "INFO":
            console.info(output);
            break;
        case "WARN":
            console.warn(output);
            break;
        case "ERROR":
            console.error(output);
            break;
    }
}

export const logger = {
    trace: (message: string, ...args: unknown[]) => log("TRACE", message, ...args),
    debug: (message: string, ...args: unknown[]) => log("DEBUG", message, ...args),
    info: (message: string, ...args: unknown[]) => log("INFO", message, ...args),
    warn: (message: string, ...args: unknown[]) => log("WARN", message, ...args),
    error: (message: string, ...args: unknown[]) => log("ERROR", message, ...args)
};
```
