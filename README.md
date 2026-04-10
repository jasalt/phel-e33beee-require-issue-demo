Demo for Phel e33beee require issue with dot separator and clojure->phel namespace alias.

Pre-requirement `composer install`.

Seems that with `src/phel/stacktrace.phel`
```
(ns phel\stacktrace)

(defn print-cause-trace [ex]
  (println ex))
```

Running a REPL reveals that dot separator and clojure ns aliasing is not working:

```
require-issue ❯❯❯ ./vendor/bin/phel
Welcome to the Phel Repl (v0.31.0-beta#e33beee)
Type "exit" or press Ctrl-D to exit.
phel:1> (require phel.stacktrace)
RuntimeException: Could not locate namespace 'phel.stacktrace' on the source paths.
in /tmp/phel/cache/compiled/phel_repl.php:304 (gen: /tmp/phel/cache/compiled/phel_repl.php:304)

#0 /tmp/phel/cache/compiled/phel_repl.php:622 (gen: /tmp/phel/cache/compiled/phel_repl.php:622) : (phel\repl\eval-namespace)
#1 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24) : eval()'d code:3 (gen: /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24) : eval()'d code:3) : (phel\repl\require-namespace)
#2 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24): eval()
#3 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Application/EvalCompiler.php(110): Phel\Compiler\Domain\Evaluator\InMemoryEvaluator->eval()
#4 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Application/EvalCompiler.php(69): Phel\Compiler\Application\EvalCompiler->evalNode()
#5 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/CompilerFacade.php(57): Phel\Compiler\Application\EvalCompiler->evalString()
#6 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/RunFacade.php(78): Phel\Compiler\CompilerFacade->eval()
#7 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(206): Phel\Run\RunFacade->eval()
#8 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(136): Phel\Run\Infrastructure\Command\ReplCommand->analyzeInputBuffer()
#9 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(114): Phel\Run\Infrastructure\Command\ReplCommand->loopReadLineAndAnalyze()
#10 /home/user/dev/phel/require-issue/vendor/symfony/console/Command/Command.php(291): Phel\Run\Infrastructure\Command\ReplCommand->execute()
#11 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(1084): Symfony\Component\Console\Command\Command->run()
#12 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(356): Symfony\Component\Console\Application->doRunCommand()
#13 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(195): Symfony\Component\Console\Application->doRun()
#14 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Console/Infrastructure/ConsoleBootstrap.php(44): Symfony\Component\Console\Application->run()
#15 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Console/ConsoleFacade.php(26): Phel\Console\Infrastructure\ConsoleBootstrap->run()
#16 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel(92): Phel\Console\ConsoleFacade->runConsole()
#17 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel(93): {closure:/home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel:10}()
#18 /home/user/dev/phel/require-issue/vendor/bin/phel(119): include('/home/user/dev/...')

phel:2> (require clojure\stacktrace)
RuntimeException: Could not locate namespace 'clojure\stacktrace' on the source paths.
in /tmp/phel/cache/compiled/phel_repl.php:304 (gen: /tmp/phel/cache/compiled/phel_repl.php:304)

#0 /tmp/phel/cache/compiled/phel_repl.php:622 (gen: /tmp/phel/cache/compiled/phel_repl.php:622) : (phel\repl\eval-namespace)
#1 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24) : eval()'d code:3 (gen: /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24) : eval()'d code:3) : (phel\repl\require-namespace)
#2 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24): eval()
#3 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Application/EvalCompiler.php(110): Phel\Compiler\Domain\Evaluator\InMemoryEvaluator->eval()
#4 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Application/EvalCompiler.php(69): Phel\Compiler\Application\EvalCompiler->evalNode()
#5 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/CompilerFacade.php(57): Phel\Compiler\Application\EvalCompiler->evalString()
#6 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/RunFacade.php(78): Phel\Compiler\CompilerFacade->eval()
#7 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(206): Phel\Run\RunFacade->eval()
#8 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(136): Phel\Run\Infrastructure\Command\ReplCommand->analyzeInputBuffer()
#9 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(114): Phel\Run\Infrastructure\Command\ReplCommand->loopReadLineAndAnalyze()
#10 /home/user/dev/phel/require-issue/vendor/symfony/console/Command/Command.php(291): Phel\Run\Infrastructure\Command\ReplCommand->execute()
#11 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(1084): Symfony\Component\Console\Command\Command->run()
#12 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(356): Symfony\Component\Console\Application->doRunCommand()
#13 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(195): Symfony\Component\Console\Application->doRun()
#14 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Console/Infrastructure/ConsoleBootstrap.php(44): Symfony\Component\Console\Application->run()
#15 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Console/ConsoleFacade.php(26): Phel\Console\Infrastructure\ConsoleBootstrap->run()
#16 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel(92): Phel\Console\ConsoleFacade->runConsole()
#17 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel(93): {closure:/home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel:10}()
#18 /home/user/dev/phel/require-issue/vendor/bin/phel(119): include('/home/user/dev/...')

phel:3> (require clojure.stacktrace)
RuntimeException: Could not locate namespace 'clojure.stacktrace' on the source paths.
in /tmp/phel/cache/compiled/phel_repl.php:304 (gen: /tmp/phel/cache/compiled/phel_repl.php:304)

#0 /tmp/phel/cache/compiled/phel_repl.php:622 (gen: /tmp/phel/cache/compiled/phel_repl.php:622) : (phel\repl\eval-namespace)
#1 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24) : eval()'d code:3 (gen: /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24) : eval()'d code:3) : (phel\repl\require-namespace)
#2 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Domain/Evaluator/InMemoryEvaluator.php(24): eval()
#3 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Application/EvalCompiler.php(110): Phel\Compiler\Domain\Evaluator\InMemoryEvaluator->eval()
#4 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/Application/EvalCompiler.php(69): Phel\Compiler\Application\EvalCompiler->evalNode()
#5 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Compiler/CompilerFacade.php(57): Phel\Compiler\Application\EvalCompiler->evalString()
#6 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/RunFacade.php(78): Phel\Compiler\CompilerFacade->eval()
#7 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(206): Phel\Run\RunFacade->eval()
#8 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(136): Phel\Run\Infrastructure\Command\ReplCommand->analyzeInputBuffer()
#9 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Run/Infrastructure/Command/ReplCommand.php(114): Phel\Run\Infrastructure\Command\ReplCommand->loopReadLineAndAnalyze()
#10 /home/user/dev/phel/require-issue/vendor/symfony/console/Command/Command.php(291): Phel\Run\Infrastructure\Command\ReplCommand->execute()
#11 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(1084): Symfony\Component\Console\Command\Command->run()
#12 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(356): Symfony\Component\Console\Application->doRunCommand()
#13 /home/user/dev/phel/require-issue/vendor/symfony/console/Application.php(195): Symfony\Component\Console\Application->doRun()
#14 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Console/Infrastructure/ConsoleBootstrap.php(44): Symfony\Component\Console\Application->run()
#15 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/src/php/Console/ConsoleFacade.php(26): Phel\Console\Infrastructure\ConsoleBootstrap->run()
#16 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel(92): Phel\Console\ConsoleFacade->runConsole()
#17 /home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel(93): {closure:/home/user/dev/phel/require-issue/vendor/phel-lang/phel-lang/bin/phel:10}()
#18 /home/user/dev/phel/require-issue/vendor/bin/phel(119): include('/home/user/dev/...')

phel:4> (require phel\stacktrace)
phel\stacktrace
phel:5> (stacktrace/print-cause-trace "Works")
Works
```
