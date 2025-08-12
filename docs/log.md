# Package `log`

Zap-based logging helpers with opinionated defaults.

## Functions
- `DefaultEncoder() zapcore.Encoder`
- `DefaultEncoderConfig() zapcore.EncoderConfig`
- `DefaultLumberjackLogger() *lumberjack.Logger`
- `DefaultOption() []zap.Option`
- `NewLogger(plugin zapcore.Core, options ...zap.Option) *zap.Logger`
- `NewStdoutPlugin(enabler zapcore.LevelEnabler) Plugin`
- `NewStderrPlugin(enabler zapcore.LevelEnabler) Plugin`
- `NewFilePlugin(filePath string, enabler zapcore.LevelEnabler) (Plugin, io.Closer)`
- `NewPlugin(writer zapcore.WriteSyncer, enabler zapcore.LevelEnabler) Plugin`

## Example
```go
logger := log.NewLogger(log.NewStdoutPlugin(zapcore.InfoLevel))
logger.Info("hello")
```