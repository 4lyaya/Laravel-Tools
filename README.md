# 🚀 DEVELOPMENT COMMANDS

## PROJECT SERVE

##### Pertama Buat dulu file-nya:
```php
php artisan make:command ProjectServeCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Symfony\Component\Process\Process;

class ProjectServeCommand extends Command
{
    protected $signature = 'project:serve
                            {--port=8000 : Port untuk Laravel}
                            {--no-npm : Lewati npm run dev}
                            {--simple : Mode sederhana tanpa animasi}';

    protected $description = 'Menjalankan Laravel dan npm run dev secara paralel untuk pengembangan cepat';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;
    private $startTime;

    public function handle()
    {
        $this->startTime = microtime(true);
        $port = $this->option('port');
        $noNpm = $this->option('no-npm');
        $simpleMode = $this->option('simple');

        $this->showHeader();
        $this->showSystemInfo($port, $noNpm);

        $processes = $this->startProcesses($port, $noNpm);

        if ($simpleMode) {
            $this->runSimpleMode($processes);
        } else {
            $this->runAnimatedMode($processes);
        }

        $this->showCompletionStats();
        return 0;
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>🚀  LARAVEL DEVELOPMENT SERVER MANAGER</>                  <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Menjalankan environment development dengan performa optimal</fg=gray> <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showSystemInfo($port, $noNpm)
    {
        $this->line("\n<fg=white;options=bold>📋 KONFIGURASI SISTEM:</>");
        $this->line("  <fg=cyan>•</> Laravel Serve: <fg=green>http://127.0.0.1:{$port}</>");
        $this->line("  <fg=cyan>•</> NPM Dev Server: " . ($noNpm ? "<fg=red>DISABLED</>" : "<fg=green>ENABLED</>"));
        $this->line("  <fg=cyan>•</> Working Directory: <fg=yellow>" . base_path() . "</>");
        $this->line("  <fg=cyan>•</> PHP Version: <fg=magenta>" . PHP_VERSION . "</>");
        $this->line("  <fg=cyan>•</> Timestamp: <fg=gray>" . date('Y-m-d H:i:s') . "</>");

        $this->line("\n<fg=white;options=bold>⏳ MEMULAI PROSES...</>\n");
    }

    private function startProcesses($port, $noNpm)
    {
        $laravel = new Process(['php', 'artisan', 'serve', '--port=' . $port], base_path());
        $laravel->setTimeout(null);

        $npm = $noNpm ? null : new Process(['npm', 'run', 'dev'], base_path());
        if ($npm) {
            $npm->setTimeout(null);
        }

        // Jalankan proses
        $laravel->start();
        if ($npm) {
            $npm->start();
        }

        return [
            'laravel' => $laravel,
            'npm' => $npm,
            'laravel_ready' => false,
            'npm_ready' => false
        ];
    }

    private function runAnimatedMode(&$processes)
    {
        $lastUpdate = 0;
        $this->showInitialStatus($processes);

        while ($this->anyProcessRunning($processes)) {
            $currentTime = microtime(true);

            // Update status setiap 100ms
            if (($currentTime - $lastUpdate) > 0.1) {
                $this->updateAnimatedDisplay($processes);
                $lastUpdate = $currentTime;
            }

            $this->processOutput($processes);
            usleep(50000); // 50ms
        }
    }

    private function runSimpleMode(&$processes)
    {
        $this->line("<fg=yellow>🔧 MODE SEDERHANA DIAKTIFKAN</>\n");

        while ($this->anyProcessRunning($processes)) {
            $this->processOutput($processes);
            usleep(100000); // 100ms
        }
    }

    private function showInitialStatus($processes)
    {
        $this->line("<fg=blue>┌───────────────────┬───────────────────┬──────────────────────┐</>");
        $this->line("<fg=blue>│</> <fg=white;options=bold>PROSES</>           <fg=blue>│</> <fg=white;options=bold>STATUS</>           <fg=blue>│</> <fg=white;options=bold>INFORMASI</>            <fg=blue>│</>");
        $this->line("<fg=blue>├───────────────────┼───────────────────┼──────────────────────┤</>");
        $this->line(sprintf(
            "<fg=blue>│</> <fg=cyan>%s</> <fg=blue>│</> %s <fg=blue>│</> %s <fg=blue>│</>",
            $this->padText("Laravel Server", 17),
            $this->padText("<yellow>⏳ STARTING</yellow>", 17),
            $this->padText("Initializing...", 20)
        ));
        $this->line(sprintf(
            "<fg=blue>│</> <fg=green>%s</> <fg=blue>│</> %s <fg=blue>│</> %s <fg=blue>│</>",
            $this->padText("Vite Dev Server", 17),
            $this->padText($processes['npm'] ? "<yellow>⏳ STARTING</yellow>" : "<red>❌ DISABLED</red>", 17),
            $this->padText($processes['npm'] ? "Building assets..." : "Skipped by user", 20)
        ));
        $this->line("<fg=blue>└───────────────────┴───────────────────┴──────────────────────┘</>");

        // Move cursor up untuk update animasi
        $this->output->write("\033[5A");
    }

    private function updateAnimatedDisplay($processes)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $runtime = number_format(microtime(true) - $this->startTime, 1);

        $laravelStatus = $processes['laravel_ready'] ?
            "<fg=green>✅ READY</fg=green>" :
            "<fg=yellow>" . $spinner . " STARTING</fg=yellow>";

        $npmStatus = $processes['npm'] ?
            ($processes['npm_ready'] ?
                "<fg=green>✅ READY</fg=green>" :
                "<fg=yellow>" . $spinner . " BUILDING</fg=yellow>") :
            "<fg=red>❌ DISABLED</fg=red>";

        // Update status lines
        $this->output->write("\033[2A"); // Move up 2 lines

        $this->line(sprintf(
            "\033[2K<fg=blue>│</> <fg=cyan>%s</> <fg=blue>│</> %s <fg=blue>│</> %s <fg=blue>│</>",
            $this->padText("Laravel Server", 17),
            $this->padText($laravelStatus, 17),
            $this->padText("Runtime: " . $runtime . "s", 20)
        ));

        $this->line(sprintf(
            "\033[2K<fg=blue>│</> <fg=green>%s</> <fg=blue>│</> %s <fg=blue>│</> %s <fg=blue>│</>",
            $this->padText("Vite Dev Server", 17),
            $this->padText($npmStatus, 17),
            $this->padText($processes['npm'] ? "Watching files..." : "Skipped by user", 20)
        ));

        $this->output->write("\033[2B"); // Move back down
    }

    private function processOutput(&$processes)
    {
        // Process Laravel output
        if ($processes['laravel']->isRunning()) {
            if ($output = $processes['laravel']->getIncrementalOutput()) {
                $this->displayOutput('LARAVEL', $output, 'cyan');
                if (str_contains($output, 'Development Server')) {
                    $processes['laravel_ready'] = true;
                }
            }
            if ($error = $processes['laravel']->getIncrementalErrorOutput()) {
                $this->displayOutput('LARAVEL-ERR', $error, 'red');
            }
        }

        // Process NPM output
        if ($processes['npm'] && $processes['npm']->isRunning()) {
            if ($output = $processes['npm']->getIncrementalOutput()) {
                $this->displayOutput('VITE', $output, 'green');
                if (str_contains($output, 'ready in') || str_contains($output, 'Local:')) {
                    $processes['npm_ready'] = true;
                }
            }
            if ($error = $processes['npm']->getIncrementalErrorOutput()) {
                $this->displayOutput('VITE-ERR', $error, 'red');
            }
        }
    }

    private function displayOutput($type, $output, $color)
    {
        $lines = explode("\n", trim($output));
        foreach ($lines as $line) {
            if (!empty(trim($line))) {
                $timestamp = date('H:i:s');
                $this->line("<fg=gray>{$timestamp}</> <fg={$color};options=bold>[{$type}]</> <fg=white>{$line}</>");
            }
        }
    }

    private function anyProcessRunning($processes)
    {
        return $processes['laravel']->isRunning() ||
            ($processes['npm'] && $processes['npm']->isRunning());
    }

    private function showCompletionStats()
    {
        $runtime = number_format(microtime(true) - $this->startTime, 1);

        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=green;options=bold>✅ DEVELOPMENT SESSION COMPLETED</>                        <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Total runtime: {$runtime} seconds</fg=gray>                    <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Session ended at: " . date('Y-m-d H:i:s') . "</fg=gray>         <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function padText($text, $length)
    {
        // Remove ANSI color codes for length calculation
        $plainText = preg_replace('/\<[^>]*\>/', '', $text);
        $plainLength = strlen($plainText);

        if ($plainLength >= $length) {
            return $text;
        }

        return $text . str_repeat(' ', $length - $plainLength);
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan project:serve` | Jalankan server development (dengan animasi) |
| `php artisan project:serve --port=3000` | Jalankan di port custom |
| `php artisan project:serve --no-npm` | Jalankan tanpa proses NPM |
| `php artisan project:serve --simple` | Jalankan dalam mode sederhana |

---

## PROJECT SETUP

##### Pertama Buat dulu file-nya:
```php
php artisan make:command ProjectSetupCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Artisan;
use Symfony\Component\Process\Process;
use Illuminate\Support\Facades\File;

class ProjectSetupCommand extends Command
{
    protected $signature = 'project:setup
                            {--no-npm : Lewati proses npm install & build}
                            {--no-migrate : Lewati migrate & seeding}
                            {--fresh : Jalankan migrate:fresh --seed (reset database)}
                            {--simple : Mode sederhana tanpa animasi}';

    protected $description = 'Setup otomatis seluruh proyek (install dependencies, copy .env, migrate, seed, build assets, dll)';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;
    private $startTime;
    private $currentSection = '';
    private $sectionStartTime = 0;

    public function handle()
    {
        $this->startTime = microtime(true);
        $this->showHeader();

        $results = [
            'env' => $this->setupEnv(),
            'composer' => $this->setupComposer(),
            'app_key' => $this->generateAppKey(),
            'storage' => $this->createStorageLink(),
            'database' => $this->setupDatabase(),
            'assets' => $this->setupAssets(),
            'optimization' => $this->optimizeApplication(),
        ];

        $this->showCompletion($results);
        return 0;
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>🏗️  LARAVEL PROJECT SETUP AUTOMATION</>                      <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Setup lengkap proyek Laravel dalam satu perintah</fg=gray>          <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        $this->line("\n<fg=white;options=bold>📋 KONFIGURASI:</>");
        $this->line("  <fg=cyan>•</> NPM Install: " . ($this->option('no-npm') ? "<fg=red>DISABLED</>" : "<fg=green>ENABLED</>"));
        $this->line("  <fg=cyan>•</> Database Migrate: " . ($this->option('no-migrate') ? "<fg=red>DISABLED</>" : "<fg=green>ENABLED</>"));
        $this->line("  <fg=cyan>•</> Fresh Database: " . ($this->option('fresh') ? "<fg=yellow>YES</>" : "<fg=gray>NO</>"));
        $this->line("  <fg=cyan>•</> Mode Animasi: " . ($this->option('simple') ? "<fg=gray>SIMPLE</>" : "<fg=magenta>FANCY</>"));

        $this->line("\n<fg=white;options=bold>🚀 MEMULAI SETUP...</>\n");
    }

    private function setupEnv()
    {
        return $this->runSection('Konfigurasi Environment', function () {
            $envPath = base_path('.env');
            $examplePath = base_path('.env.example');

            if (!File::exists($envPath)) {
                if (File::exists($examplePath)) {
                    File::copy($examplePath, $envPath);
                    return ['status' => 'success', 'message' => 'File .env dibuat dari .env.example'];
                } else {
                    return ['status' => 'warning', 'message' => '.env.example tidak ditemukan'];
                }
            }
            return ['status' => 'skipped', 'message' => 'File .env sudah ada'];
        });
    }

    private function setupComposer()
    {
        return $this->runSection('Install Composer Dependencies', function () {
            $this->execProcess(['composer', 'install', '--no-interaction', '--prefer-dist']);
            return ['status' => 'success', 'message' => 'Dependencies berhasil diinstall'];
        });
    }

    private function generateAppKey()
    {
        return $this->runSection('Generate Application Key', function () {
            if (!env('APP_KEY')) {
                Artisan::call('key:generate', ['--force' => true]);
                return ['status' => 'success', 'message' => 'APP_KEY berhasil digenerate'];
            }
            return ['status' => 'skipped', 'message' => 'APP_KEY sudah ada'];
        });
    }

    private function createStorageLink()
    {
        return $this->runSection('Create Storage Link', function () {
            if (!file_exists(public_path('storage'))) {
                Artisan::call('storage:link');
                return ['status' => 'success', 'message' => 'Storage link berhasil dibuat'];
            }
            return ['status' => 'skipped', 'message' => 'Storage link sudah ada'];
        });
    }

    private function setupDatabase()
    {
        if ($this->option('no-migrate')) {
            return ['status' => 'skipped', 'message' => 'Database setup dilewati'];
        }

        return $this->runSection('Setup Database', function () {
            if ($this->option('fresh')) {
                Artisan::call('migrate:fresh', ['--seed' => true, '--force' => true]);
                return ['status' => 'success', 'message' => 'Database direset dan di-seed ulang'];
            } else {
                Artisan::call('migrate', ['--seed' => true, '--force' => true]);
                return ['status' => 'success', 'message' => 'Migration & seeding selesai'];
            }
        });
    }

    private function setupAssets()
    {
        if ($this->option('no-npm')) {
            return ['status' => 'skipped', 'message' => 'Asset build dilewati'];
        }

        return $this->runSection('Build Frontend Assets', function () {
            $this->execProcess(['npm', 'ci', '--silent']);
            $this->execProcess(['npm', 'run', 'build', '--silent']);
            return ['status' => 'success', 'message' => 'Assets berhasil dibuild'];
        });
    }

    private function optimizeApplication()
    {
        return $this->runSection('Application Optimization', function () {
            Artisan::call('optimize:clear');
            Artisan::call('optimize');
            Artisan::call('event:cache');
            Artisan::call('view:cache');
            return ['status' => 'success', 'message' => 'Aplikasi dioptimalkan'];
        });
    }

    private function runSection($title, callable $callback)
    {
        $this->currentSection = $title;
        $this->sectionStartTime = microtime(true);

        if (!$this->option('simple')) {
            $this->showAnimatedSection($title, 'start');
        } else {
            $this->line("<fg=cyan>▶</> {$title}...");
        }

        try {
            $result = $callback();

            $duration = number_format(microtime(true) - $this->sectionStartTime, 2);
            $result['duration'] = $duration;

            if (!$this->option('simple')) {
                $this->showAnimatedSection($title, 'complete', $result);
            } else {
                $this->showSimpleResult($result, $title);
            }

            return $result;

        } catch (\Throwable $e) {
            $duration = number_format(microtime(true) - $this->sectionStartTime, 2);

            if (!$this->option('simple')) {
                $this->showAnimatedSection($title, 'error', ['duration' => $duration]);
            }

            $this->error("❌ Gagal: {$title}");
            $this->error("   {$e->getMessage()}");

            return ['status' => 'error', 'message' => $e->getMessage(), 'duration' => $duration];
        }
    }

    private function showAnimatedSection($title, $state, $result = null)
    {
        static $lineCount = 0;

        // Clear previous animation lines
        for ($i = 0; $i < $lineCount; $i++) {
            $this->output->write("\033[1A\033[2K");
        }

        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $lines = [];
        $currentLine = '';

        switch ($state) {
            case 'start':
                $currentLine = "<fg=yellow>{$spinner}</> <fg=cyan>{$title}</> <fg=gray>...</>";
                break;

            case 'complete':
                $icon = $result['status'] === 'success' ? '✅' :
                    ($result['status'] === 'skipped' ? '⚡' : '⚠️');
                $color = $result['status'] === 'success' ? 'green' :
                    ($result['status'] === 'skipped' ? 'yellow' : 'blue');
                $duration = $result['duration'] ?? '0.00';
                $currentLine = "{$icon} <fg={$color}>{$title}</> <fg=gray>({$duration}s)</>";
                if (isset($result['message'])) {
                    $lines[] = "   <fg=gray>{$result['message']}</>";
                }
                break;

            case 'error':
                $duration = $result['duration'] ?? '0.00';
                $currentLine = "❌ <fg=red>{$title}</> <fg=gray>({$duration}s)</>";
                break;
        }

        array_unshift($lines, $currentLine);
        $lineCount = count($lines);

        foreach ($lines as $line) {
            $this->line($line);
        }
    }

    private function showSimpleResult($result, $title)
    {
        $icon = match ($result['status']) {
            'success' => '✅',
            'skipped' => '⚡',
            'warning' => '⚠️',
            'error' => '❌',
            default => '🔹'
        };

        $color = match ($result['status']) {
            'success' => 'green',
            'skipped' => 'yellow',
            'warning' => 'blue',
            'error' => 'red',
            default => 'gray'
        };

        $duration = $result['duration'] ?? '0.00';
        $this->line("{$icon} <fg={$color}>{$title}</> <fg=gray>({$duration}s)</>");

        if (isset($result['message'])) {
            $this->line("   <fg=gray>{$result['message']}</>");
        }
    }

    private function showCompletion($results)
    {
        $totalTime = number_format(microtime(true) - $this->startTime, 2);
        $successCount = count(array_filter($results, fn($r) => $r['status'] === 'success'));
        $skippedCount = count(array_filter($results, fn($r) => $r['status'] === 'skipped'));
        $errorCount = count(array_filter($results, fn($r) => $r['status'] === 'error'));

        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=green;options=bold>✅ SETUP COMPLETE</>                                      <fg=blue>║</>");
        $this->line("<fg=blue>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=blue>║</> <fg=white>Ringkasan:</>                                              <fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=green>✅ {$successCount} berhasil</>  <fg=yellow>⚡ {$skippedCount} dilewati</>  <fg=red>❌ {$errorCount} gagal</>     <fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=gray>Total waktu: {$totalTime} detik</>                          <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        if ($errorCount === 0) {
            $this->line("\n<fg=green;options=bold>🎉 Proyek siap digunakan! Jalankan:</>");
            $this->line("  <fg=cyan>php artisan serve</>          <fg=gray># Untuk development server</>");
            $this->line("  <fg=cyan>php artisan project:serve</>  <fg=gray># Dengan hot reload</>");
        } else {
            $this->line("\n<fg=yellow;options=bold>⚠️  Beberapa tahap gagal. Periksa error di atas.</>");
        }
    }

    protected function execProcess(array $command)
    {
        if ($this->option('simple')) {
            $this->line("   <fg=gray>$ " . implode(' ', $command) . "</>");
        }

        if (is_array($command)) {
            $process = new Process($command, base_path());
        } else {
            $process = Process::fromShellCommandline($command, base_path());
        }

        $process->setTimeout(300); // 5 minutes timeout

        // Untuk mode animasi, kita tampilkan output real-time
        if (!$this->option('simple')) {
            $process->run(function ($type, $buffer) {
                $lines = explode("\n", trim($buffer));
                foreach ($lines as $line) {
                    if (!empty(trim($line))) {
                        $this->output->write("   <fg=gray>{$line}</>\n");
                    }
                }
            });
        } else {
            $process->run();
        }

        if (!$process->isSuccessful()) {
            throw new \RuntimeException("Command failed: " . $process->getErrorOutput());
        }
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan project:setup` | Setup project lengkap dengan animasi |
| `php artisan project:setup --simple` | Setup dalam mode sederhana |
| `php artisan project:setup --no-npm --fresh` | Setup tanpa NPM dan reset database |
| `php artisan project:setup --no-npm` | Setup hanya composer + migrasi database |

---

# 👥 USER MANAGEMENT COMMANDS

## USER CREATE

##### Pertama Buat dulu file-nya:
```php
php artisan make:command CreateUserCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\User;
use Illuminate\Support\Facades\Hash;

class CreateUserCommand extends Command
{
    protected $signature = 'user:create
                            {--name= : Nama user (opsional)}
                            {--role= : Role user (admin/guru) - opsional}
                            {--quick : Mode cepat dengan nilai default}';

    protected $description = 'Buat user baru dengan domain email otomatis 😎';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;

    public function handle()
    {
        $this->showHeader();

        if ($this->option('quick')) {
            return $this->quickMode();
        }

        return $this->interactiveMode();
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>👤 USER CREATION WIZARD</>                                  <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Buat user baru dengan sistem email otomatis</fg=gray>               <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function interactiveMode()
    {
        $this->line("\n<fg=white;options=bold>📝 INPUT DATA USER:</>");

        // Input data dengan animasi
        $name = $this->getInputWithSpinner('Nama lengkap', $this->option('name'));
        $role = $this->getRoleWithSpinner($this->option('role'));
        $password = $this->getPasswordWithSpinner();

        // Generate email
        $emailData = $this->generateEmail($name);
        $email = $emailData['email'];
        $username = $emailData['username'];

        $this->showUserPreview($name, $email, $role);

        if ($this->confirmWithStyle('Konfirmasi pembuatan user?')) {
            return $this->createUser($name, $email, $password, $role);
        }

        $this->showCancellation();
        return 1;
    }

    private function quickMode()
    {
        $this->line("\n<fg=yellow>⚡ MODE CEPAT DIAKTIFKAN</>");

        $name = $this->option('name') ?: 'Default User';
        $role = $this->option('role') ?: 'guru';
        $password = 'password123'; // Default password untuk quick mode

        $emailData = $this->generateEmail($name);
        $email = $emailData['email'];

        $this->line("\n<fg=white;options=bold>🚀 MEMBUAT USER DENGAN SETTING DEFAULT:</>");
        $this->showQuickPreview($name, $email, $role);

        return $this->createUser($name, $email, $password, $role, true);
    }

    private function getInputWithSpinner($label, $default = null)
    {
        $this->showSpinner("{$label}...");

        if ($default) {
            $this->hideSpinner();
            $this->line("<fg=green>✅</> <fg=cyan>{$label}:</> <fg=white>{$default}</> <fg=gray>(from option)</>");
            return $default;
        }

        $this->hideSpinner();
        $value = $this->ask("{$label}");

        // Validasi input tidak kosong
        while (empty(trim($value))) {
            $this->error('  ❌ Input tidak boleh kosong!');
            $value = $this->ask("{$label}");
        }

        return trim($value);
    }

    private function getRoleWithSpinner($default = null)
    {
        $this->showSpinner("Memilih role...");

        if ($default && in_array($default, ['admin', 'guru'])) {
            $this->hideSpinner();
            $this->line("<fg=green>✅</> <fg=cyan>Role:</> <fg=white>" . ucfirst($default) . "</> <fg=gray>(from option)</>");
            return $default;
        }

        $this->hideSpinner();
        $role = $this->choice(
            'Pilih role user',
            ['admin' => '👑 Administrator', 'guru' => '👨‍🏫 Guru'],
            'guru'
        );

        return $role;
    }

    private function getPasswordWithSpinner()
    {
        $this->showSpinner("Membuat password...");
        $this->hideSpinner();

        $password = $this->secret('🔒  Password user');

        // Validasi password
        while (strlen($password) < 6) {
            $this->error('  ❌ Password minimal 6 karakter!');
            $password = $this->secret('🔒  Password user');
        }

        $confirmPassword = $this->secret('🔒  Konfirmasi password');

        while ($password !== $confirmPassword) {
            $this->error('  ❌ Password tidak cocok!');
            $password = $this->secret('🔒  Password user');
            $confirmPassword = $this->secret('🔒  Konfirmasi password');
        }

        return $password;
    }

    private function generateEmail($name)
    {
        $this->showSpinner("Generate email otomatis...");
        usleep(800000); // Simulate processing

        $username = strtolower(preg_replace('/[^a-zA-Z0-9.]/', '', str_replace(' ', '.', trim($name))));
        $email = $username . '@mypiketmuh.id';

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Email generated:</> <fg=white>{$email}</>");

        return ['email' => $email, 'username' => $username];
    }

    private function showUserPreview($name, $email, $role)
    {
        $this->line("\n<fg=blue>┌──────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=blue>│</> <fg=white;options=bold>📋 PREVIEW DATA USER</>                                  <fg=blue>│</>");
        $this->line("<fg=blue>├──────────────────────────────────────────────────────────────┤</>");
        $this->line(sprintf(
            "<fg=blue>│</> <fg=cyan>%-12s:</> <fg=white>%s</>%s<fg=blue>│</>",
            "Nama",
            $name,
            str_repeat(' ', 36 - strlen($name))
        ));
        $this->line(sprintf(
            "<fg=blue>│</> <fg=cyan>%-12s:</> <fg=white>%s</>%s<fg=blue>│</>",
            "Email",
            $email,
            str_repeat(' ', 36 - strlen($email))
        ));
        $this->line(sprintf(
            "<fg=blue>│</> <fg=cyan>%-12s:</> <fg=%s>%s</>%s<fg=blue>│</>",
            "Role",
            $role === 'admin' ? 'yellow' : 'green',
            strtoupper($role),
            str_repeat(' ', 37 - strlen($role))
        ));
        $this->line("<fg=blue>└──────────────────────────────────────────────────────────────┘</>");
    }

    private function showQuickPreview($name, $email, $role)
    {
        $this->line("\n<fg=yellow>┌──────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=yellow>│</> <fg=white;options=bold>⚡ QUICK MODE - DEFAULT SETTINGS</>                         <fg=yellow>│</>");
        $this->line("<fg=yellow>├──────────────────────────────────────────────────────────────┤</>");
        $this->line("<fg=yellow>│</> <fg=cyan>Nama  :</> <fg=white>{$name}</>" . str_repeat(' ', 40 - strlen($name)) . "<fg=yellow>│</>");
        $this->line("<fg=yellow>│</> <fg=cyan>Email :</> <fg=white>{$email}</" . str_repeat(' ', 40 - strlen($email)) . "<fg=yellow>│</>");
        $this->line("<fg=yellow>│</> <fg=cyan>Role  :</> <fg=" . ($role === 'admin' ? 'yellow' : 'green') . ">" . strtoupper($role) . "</" . str_repeat(' ', 42 - strlen($role)) . "<fg=yellow>│</>");
        $this->line("<fg=yellow>│</> <fg=cyan>Pass  :</> <fg=gray>password123 (default)</" . str_repeat(' ', 25) . "<fg=yellow>│</>");
        $this->line("<fg=yellow>└──────────────────────────────────────────────────────────────┘</>");
    }

    private function confirmWithStyle($question)
    {
        $this->newLine();
        return $this->confirm(
            "<fg=yellow>❓</> <fg=white>{$question}</> <fg=gray>(yes/no)</>",
            true
        );
    }

    private function createUser($name, $email, $password, $role, $isQuick = false)
    {
        $this->showSpinner("Membuat user di database...");

        // Cek duplikasi email
        if (User::where('email', $email)->exists()) {
            $this->hideSpinner();
            $this->showError("Email <fg=white>{$email}</> sudah terdaftar!");
            $this->line("<fg=gray>Gunakan nama yang berbeda atau edit manual.</>");
            return 1;
        }

        try {
            User::create([
                'name' => $name,
                'email' => $email,
                'password' => Hash::make($password),
                'role' => $role,
                'email_verified_at' => now(),
            ]);

            $this->hideSpinner();
            $this->showSuccess($name, $email, $role, $isQuick);
            return 0;

        } catch (\Exception $e) {
            $this->hideSpinner();
            $this->showError("Gagal membuat user: " . $e->getMessage());
            return 1;
        }
    }

    private function showSuccess($name, $email, $role, $isQuick = false)
    {
        $this->newLine();
        $this->line("<fg=green>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=green>║</> <fg=white;options=bold>✅ USER BERHASIL DIBUAT!</>                                  <fg=green>║</>");
        $this->line("<fg=green>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=green>║</> <fg=cyan>Nama  :</> <fg=white>{$name}</>" . str_repeat(' ', 40 - strlen($name)) . "<fg=green>║</>");
        $this->line("<fg=green>║</> <fg=cyan>Email :</> <fg=white>{$email}</" . str_repeat(' ', 40 - strlen($email)) . "<fg=green>║</>");
        $this->line("<fg=green>║</> <fg=cyan>Role  :</> <fg=" . ($role === 'admin' ? 'yellow' : 'green') . ">" . strtoupper($role) . "</" . str_repeat(' ', 42 - strlen($role)) . "<fg=green>║</>");
        if ($isQuick) {
            $this->line("<fg=green>║</> <fg=yellow>⚠️  Gunakan default password: password123</" . str_repeat(' ', 19) . "<fg=green>║</>");
        }
        $this->line("<fg=green>╚══════════════════════════════════════════════════════════════╝</>");

        $this->newLine();
        $this->line("<fg=gray>💡 Tips: User dapat login langsung ke sistem.</>");
    }

    private function showError($message)
    {
        $this->newLine();
        $this->line("<fg=red>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=red>║</> <fg=white;options=bold>❌ GAGAL MEMBUAT USER</>                                    <fg=red>║</>");
        $this->line("<fg=red>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=red>║</> <fg=white>{$message}</" . str_repeat(' ', 54 - strlen(strip_tags($message))) . "<fg=red>║</>");
        $this->line("<fg=red>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showCancellation()
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>⏹️  PROSES DIBATALKAN</>                                    <fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Tidak ada user yang dibuat.</fg=gray>                         <fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K"); // Clear line
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan user:create` | Mode interaktif normal |
| `php artisan user:create --quick --name="John Doe" --role=admin` | Mode cepat (non-interaktif) |
| `php artisan user:create --name="Budi Santoso"` | Buat user dengan nama spesifik |

---

## USER DELETE

##### Pertama Buat dulu file-nya:
```php
php artisan make:command DeleteUserCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\User;

class DeleteUserCommand extends Command
{
    protected $signature = 'user:delete
                            {--role= : Filter user berdasarkan role (admin/guru/dll)}
                            {--limit=50 : Limit jumlah data yang ditampilkan (default 50)}
                            {--id= : Hapus user berdasarkan ID langsung}
                            {--force : Skip konfirmasi penghapusan}
                            {--search= : Cari user berdasarkan nama/email}';

    protected $description = 'Hapus user berdasarkan pilihan interaktif (0 sampai total data)';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;

    public function handle()
    {
        $this->showHeader();

        // Mode langsung dengan ID
        if ($this->option('id')) {
            return $this->deleteByIdMode();
        }

        return $this->interactiveMode();
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>🗑️  USER DELETION MANAGER</>                                  <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Hapus user dengan sistem seleksi yang aman</fg=gray>                 <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function deleteByIdMode()
    {
        $userId = $this->option('id');

        $this->showSpinner("Mencari user ID: {$userId}...");
        $user = User::find($userId);
        $this->hideSpinner();

        if (!$user) {
            $this->showError("User dengan ID <fg=white>{$userId}</> tidak ditemukan!");
            return 1;
        }

        $this->showUserDetail($user);

        if ($this->option('force') || $this->confirmWithStyle("Yakin ingin menghapus user ini?")) {
            return $this->executeDeletion($user, true);
        }

        $this->showCancellation();
        return 0;
    }

    private function interactiveMode()
    {
        $role = $this->option('role');
        $limit = (int) $this->option('limit') ?: 50;
        $search = $this->option('search');

        $this->line("\n<fg=white;options=bold>🔍 MENCARI USER...</>");
        $this->showSearchCriteria($role, $limit, $search);

        $this->showSpinner("Loading data user...");
        $users = $this->fetchUsers($role, $limit, $search);
        $this->hideSpinner();

        if ($users->isEmpty()) {
            $this->showNoUsersFound();
            return 0;
        }

        $this->showUsersTable($users);

        $selectedUser = $this->selectUser($users);
        if (!$selectedUser) {
            return 0;
        }

        return $this->executeDeletion($selectedUser);
    }

    private function fetchUsers($role, $limit, $search)
    {
        $query = User::query()
            ->when($role, fn($q) => $q->where('role', $role))
            ->when($search, fn($q) => $q->where(function ($q) use ($search) {
                $q->where('name', 'like', "%{$search}%")
                    ->orWhere('email', 'like', "%{$search}%");
            }))
            ->orderBy('name', 'asc')
            ->limit($limit);

        return $query->get(['id', 'name', 'email', 'role', 'created_at']);
    }

    private function showSearchCriteria($role, $limit, $search)
    {
        $criteria = [];
        if ($role)
            $criteria[] = "<fg=cyan>Role:</> <fg=white>{$role}</>";
        if ($search)
            $criteria[] = "<fg=cyan>Search:</> <fg=white>{$search}</>";
        $criteria[] = "<fg=cyan>Limit:</> <fg=white>{$limit}</>";

        $this->line("  " . implode(' | ', $criteria));
    }

    private function showUsersTable($users)
    {
        $this->newLine();
        $this->line("<fg=blue>┌──────────────────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=blue>│</> <fg=white;options=bold>📋 DAFTAR USER YANG TERSEDIA</>" . str_repeat(' ', 36) . "<fg=blue>│</>");
        $this->line("<fg=blue>├─────┬────────────┬──────────────────────┬──────────────────┬─────────────────────┤</>");
        $this->line("<fg=blue>│</> <fg=white>No</>  <fg=blue>│</> <fg=white>ID</>        <fg=blue>│</> <fg=white>Nama</>               <fg=blue>│</> <fg=white>Role</>            <fg=blue>│</> <fg=white>Dibuat</>             <fg=blue>│</>");
        $this->line("<fg=blue>├─────┼────────────┼──────────────────────┼──────────────────┼─────────────────────┤</>");

        foreach ($users as $i => $user) {
            $roleColor = $user->role === 'admin' ? 'yellow' : 'green';
            $created = $user->created_at?->format('d/m/Y H:i') ?? '—';

            $this->line(sprintf(
                "<fg=blue>│</> <fg=cyan>%-3s</> <fg=blue>│</> <fg=gray>%-10s</> <fg=blue>│</> <fg=white>%-20s</> <fg=blue>│</> <fg=%s>%-16s</> <fg=blue>│</> <fg=gray>%-19s</> <fg=blue>│</>",
                $i,
                $user->id,
                $this->truncate($user->name, 20),
                $roleColor,
                ucfirst($user->role),
                $created
            ));
        }

        $this->line("<fg=blue>└─────┴────────────┴──────────────────────┴──────────────────┴─────────────────────┘</>");
        $this->newLine();
    }

    private function selectUser($users)
    {
        $maxNumber = count($users) - 1;

        $choice = $this->askWithStyle(
            "Pilih user untuk dihapus",
            "Masukkan nomor (0-{$maxNumber}) atau ketik 'cancel' untuk batal"
        );

        if (strtolower($choice) === 'cancel') {
            return null;
        }

        if (!is_numeric($choice) || $choice < 0 || $choice > $maxNumber) {
            $this->showError("Nomor tidak valid! Harus antara 0 dan {$maxNumber}.");
            return null;
        }

        $selectedUser = $users[$choice];
        $this->showUserDetail($selectedUser);

        if (!$this->confirmWithStyle("Konfirmasi penghapusan user ini?")) {
            return null;
        }

        return $selectedUser;
    }

    private function showUserDetail($user)
    {
        $this->newLine();
        $this->line("<fg=yellow>┌──────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=yellow>│</> <fg=white;options=bold>👤 DETAIL USER YANG AKAN DIHAPUS</>" . str_repeat(' ', 23) . "<fg=yellow>│</>");
        $this->line("<fg=yellow>├──────────────────────────────────────────────────────────────┤</>");
        $this->line(sprintf(
            "<fg=yellow>│</> <fg=cyan>%-8s:</> <fg=white>%s</>%s<fg=yellow>│</>",
            "ID",
            $user->id,
            str_repeat(' ', 40 - strlen((string) $user->id))
        ));
        $this->line(sprintf(
            "<fg=yellow>│</> <fg=cyan>%-8s:</> <fg=white>%s</>%s<fg=yellow>│</>",
            "Nama",
            $user->name,
            str_repeat(' ', 40 - strlen($user->name))
        ));
        $this->line(sprintf(
            "<fg=yellow>│</> <fg=cyan>%-8s:</> <fg=white>%s</>%s<fg=yellow>│</>",
            "Email",
            $user->email,
            str_repeat(' ', 40 - strlen($user->email))
        ));
        $this->line(sprintf(
            "<fg=yellow>│</> <fg=cyan>%-8s:</> <fg=%s>%s</>%s<fg=yellow>│</>",
            "Role",
            $user->role === 'admin' ? 'yellow' : 'green',
            strtoupper($user->role),
            str_repeat(' ', 41 - strlen($user->role))
        ));
        $this->line(sprintf(
            "<fg=yellow>│</> <fg=cyan>%-8s:</> <fg=gray>%s</>%s<fg=yellow>│</>",
            "Dibuat",
            $user->created_at?->format('d/m/Y H:i') ?? '—',
            str_repeat(' ', 33)
        ));
        $this->line("<fg=yellow>└──────────────────────────────────────────────────────────────┘</>");
    }

    private function executeDeletion($user, $isIdMode = false)
    {
        $this->showSpinner("Menghapus user dari database...");

        try {
            $userName = $user->name;
            $userEmail = $user->email;
            $userId = $user->id;

            $user->delete();

            $this->hideSpinner();
            $this->showSuccess($userName, $userEmail, $userId, $isIdMode);
            return 0;

        } catch (\Exception $e) {
            $this->hideSpinner();
            $this->showError("Gagal menghapus user: " . $e->getMessage());
            return 1;
        }
    }

    private function showSuccess($userName, $userEmail, $userId, $isIdMode = false)
    {
        $this->newLine();
        $this->line("<fg=green>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=green>║</> <fg=white;options=bold>✅ USER BERHASIL DIHAPUS!</>" . str_repeat(' ', 28) . "<fg=green>║</>");
        $this->line("<fg=green>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=green>║</>" . str_repeat(' ', 58) . "<fg=green>║</>");
        $this->line(sprintf(
            "<fg=green>║</> <fg=cyan>%-8s:</> <fg=white>%s</>%s<fg=green>║</>",
            "Nama",
            $userName,
            str_repeat(' ', 40 - strlen($userName))
        ));
        $this->line(sprintf(
            "<fg=green>║</> <fg=cyan>%-8s:</> <fg=white>%s</>%s<fg=green>║</>",
            "Email",
            $userEmail,
            str_repeat(' ', 40 - strlen($userEmail))
        ));
        $this->line(sprintf(
            "<fg=green>║</> <fg=cyan>%-8s:</> <fg=white>%s</>%s<fg=green>║</>",
            "ID",
            $userId,
            str_repeat(' ', 40 - strlen((string) $userId))
        ));
        if ($isIdMode) {
            $this->line("<fg=green>║</> <fg=yellow>⚡ Mode: Direct ID deletion</" . str_repeat(' ', 28) . "<fg=green>║</>");
        }
        $this->line("<fg=green>║</>" . str_repeat(' ', 58) . "<fg=green>║</>");
        $this->line("<fg=green>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showNoUsersFound()
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>🔍 TIDAK ADA USER DITEMUKAN</>" . str_repeat(' ', 27) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>║</>" . str_repeat(' ', 58) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Tidak ada user yang sesuai dengan kriteria pencarian.</>  <fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Coba ubah filter role, search, atau limit.</>            <fg=yellow>║</>");
        $this->line("<fg=yellow>║</>" . str_repeat(' ', 58) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showError($message)
    {
        $this->newLine();
        $this->line("<fg=red>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=red>║</> <fg=white;options=bold>❌ GAGAL MENGHAPUS USER</>" . str_repeat(' ', 31) . "<fg=red>║</>");
        $this->line("<fg=red>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=red>║</> <fg=white>{$message}</" . str_repeat(' ', 54 - strlen(strip_tags($message))) . "<fg=red>║</>");
        $this->line("<fg=red>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showCancellation()
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>⏹️  PROSES DIBATALKAN</>" . str_repeat(' ', 35) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Tidak ada user yang dihapus.</fg=gray>" . str_repeat(' ', 27) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function askWithStyle($title, $prompt)
    {
        $this->line("<fg=cyan>❓ {$title}</>");
        return $this->ask("<fg=gray>  {$prompt}</>");
    }

    private function confirmWithStyle($question)
    {
        return $this->confirm("<fg=yellow>❓ {$question}</>", false);
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K"); // Clear line
    }

    private function truncate($string, $length)
    {
        if (strlen($string) <= $length) {
            return $string;
        }
        return substr($string, 0, $length - 3) . '...';
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan user:delete --role=admin` | Hapus user berdasarkan role |
| `php artisan user:delete --search="john"` | Hapus berdasarkan hasil pencarian |
| `php artisan user:delete --id=123 --force` | Hapus langsung berdasarkan ID |
| `php artisan user:delete --limit=100 --role=guru` | Custom limit dan filter role |

---

## USER INSPECT

##### Pertama Buat dulu file-nya:
```php
php artisan make:command InspectUserCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use App\Models\User;

class InspectUserCommand extends Command
{
    protected $signature = 'user:inspect
                            {--id= : Lihat user berdasarkan ID}
                            {--email= : Lihat user berdasarkan email}
                            {--search= : Cari nama atau email (LIKE)}
                            {--role= : Filter berdasarkan role (admin/guru)}
                            {--limit=10 : Limit hasil (default 10)}
                            {--export= : Export ke file (json/csv)}';

    protected $description = 'Cek / cari data user (list, filter, sort alphabetically)';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;

    public function handle()
    {
        $this->showHeader();

        // Handle export option
        if ($this->option('export')) {
            return $this->exportMode();
        }

        $id = $this->option('id');
        $email = $this->option('email');
        $search = $this->option('search');
        $role = $this->option('role');
        $limit = (int) $this->option('limit') ?: 10;

        if ($id) {
            return $this->showUserById($id);
        }

        if ($email) {
            return $this->showUserByEmail($email);
        }

        if ($search) {
            return $this->showSearchResults($search, $role, $limit);
        }

        return $this->showUserList($role, $limit);
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>🔍 USER INSPECTION TOOL</>                                   <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Cari dan inspeksi data user dengan berbagai filter</fg=gray>         <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showUserById($id)
    {
        $this->showSpinner("Mencari user ID: {$id}...");
        $user = User::find($id);
        $this->hideSpinner();

        if (!$user) {
            $this->showError("User dengan ID <fg=white>{$id}</> tidak ditemukan!");
            return 1;
        }

        $this->showUserDetail($user, 'ID Search');
        return 0;
    }

    private function showUserByEmail($email)
    {
        $this->showSpinner("Mencari user email: {$email}...");
        $user = User::where('email', $email)->first();
        $this->hideSpinner();

        if (!$user) {
            $this->showError("User dengan email <fg=white>{$email}</> tidak ditemukan!");
            return 1;
        }

        $this->showUserDetail($user, 'Email Search');
        return 0;
    }

    private function showSearchResults($search, $role, $limit)
    {
        $this->line("\n<fg=white;options=bold>🔍 PENCARIAN USER:</>");
        $this->showSearchCriteria($search, $role, $limit);

        $this->showSpinner("Menjalankan pencarian...");
        $users = User::query()
            ->when($role, fn($q) => $q->where('role', $role))
            ->where(function ($q) use ($search) {
                $q->where('name', 'like', "%{$search}%")
                    ->orWhere('email', 'like', "%{$search}%");
            })
            ->orderBy('name', 'asc')
            ->limit($limit)
            ->get(['id', 'name', 'email', 'role', 'created_at', 'email_verified_at']);
        $this->hideSpinner();

        if ($users->isEmpty()) {
            $this->showNoResults($search);
            return 0;
        }

        $this->showUsersTable($users, "Hasil Pencarian: '{$search}'");
        $this->showResultsSummary($users->count(), $limit);

        return 0;
    }

    private function showUserList($role, $limit)
    {
        $this->line("\n<fg=white;options=bold>📋 DAFTAR USER:</>");
        $this->showSearchCriteria('all', $role, $limit);

        $this->showSpinner("Mengambil data user...");
        $users = User::query()
            ->when($role, fn($q) => $q->where('role', $role))
            ->orderBy('name', 'asc')
            ->limit($limit)
            ->get(['id', 'name', 'email', 'role', 'created_at', 'email_verified_at']);
        $this->hideSpinner();

        if ($users->isEmpty()) {
            $this->showNoUsers();
            return 0;
        }

        $this->showUsersTable($users, "User List - Sorted Alphabetically");
        $this->showResultsSummary($users->count(), $limit);

        return 0;
    }

    private function showUserDetail($user, $context = 'User Detail')
    {
        $roleColor = $user->role === 'admin' ? 'yellow' : 'green';
        $verifiedStatus = $user->email_verified_at ?
            "<fg=green>✅ " . $user->email_verified_at->format('d/m/Y H:i') . "</>" :
            "<fg=red>❌ Not Verified</>";

        $this->newLine();
        $this->line("<fg=blue>┌──────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=blue>│</> <fg=white;options=bold>👤 {$context}</>" . str_repeat(' ', 50 - strlen($context)) . "<fg=blue>│</>");
        $this->line("<fg=blue>├──────────────────────────────────────────────────────────────┤</>");

        $this->showDetailRow("ID", $user->id);
        $this->showDetailRow("Nama", $user->name);
        $this->showDetailRow("Email", $user->email);
        $this->showDetailRow("Role", "<fg={$roleColor}>" . strtoupper($user->role) . "</>");
        $this->showDetailRow("Verified", $verifiedStatus);
        $this->showDetailRow("Created", $user->created_at->format('d/m/Y H:i'));
        $this->showDetailRow("Updated", $user->updated_at->format('d/m/Y H:i'));

        $this->line("<fg=blue>└──────────────────────────────────────────────────────────────┘</>");

        // Quick actions suggestion
        $this->newLine();
        $this->line("<fg=gray>💡 Quick Actions:</>");
        $this->line("  <fg=cyan>php artisan user:delete --id={$user->id}</>    <fg=gray># Hapus user ini</>");
        $this->line("  <fg=cyan>php artisan user:inspect --role={$user->role}</> <fg=gray># Lihat user dengan role sama</>");
    }

    private function showUsersTable($users, $title)
    {
        $this->newLine();
        $this->line("<fg=blue>┌──────────────────────────────────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=blue>│</> <fg=white;options=bold>📋 {$title}</>" . str_repeat(' ', 85 - strlen($title)) . "<fg=blue>│</>");
        $this->line("<fg=blue>├─────┬──────────────────────┬──────────────────────────┬────────────┬─────────────────────┤</>");
        $this->line("<fg=blue>│</> <fg=white>ID</>   <fg=blue>│</> <fg=white>Nama</>               <fg=blue>│</> <fg=white>Email</>                   <fg=blue>│</> <fg=white>Role</>      <fg=blue>│</> <fg=white>Dibuat</>             <fg=blue>│</>");
        $this->line("<fg=blue>├─────┼──────────────────────┼──────────────────────────┼────────────┼─────────────────────┤</>");

        foreach ($users as $user) {
            $roleColor = $user->role === 'admin' ? 'yellow' : 'green';
            $verifiedIcon = $user->email_verified_at ? '✅' : '❌';

            $this->line(sprintf(
                "<fg=blue>│</> <fg=cyan>%-5s</> <fg=blue>│</> <fg=white>%-20s</> <fg=blue>│</> <fg=gray>%-24s</> <fg=blue>│</> <fg=%s>%-10s</> <fg=blue>│</> <fg=gray>%-19s</> <fg=blue>│</>",
                $user->id,
                $this->truncate($user->name, 20),
                $this->truncate($user->email, 24),
                $roleColor,
                ucfirst($user->role),
                $user->created_at->format('d/m/Y H:i')
            ));
        }

        $this->line("<fg=blue>└─────┴──────────────────────┴──────────────────────────┴────────────┴─────────────────────┘</>");
    }

    private function showDetailRow($label, $value)
    {
        $valueLength = strlen(strip_tags($value)); // Remove tags for length calculation
        $padding = 50 - $valueLength;
        $this->line("<fg=blue>│</> <fg=cyan>" . str_pad($label, 12) . ":</> <fg=white>{$value}</>" . str_repeat(' ', $padding) . "<fg=blue>│</>");
    }

    private function showSearchCriteria($search, $role, $limit)
    {
        $criteria = [];
        if ($search !== 'all')
            $criteria[] = "<fg=cyan>Search:</> <fg=white>{$search}</>";
        if ($role)
            $criteria[] = "<fg=cyan>Role:</> <fg=white>{$role}</>";
        $criteria[] = "<fg=cyan>Limit:</> <fg=white>{$limit}</>";

        $this->line("  " . implode(' | ', $criteria));
    }

    private function showResultsSummary($count, $limit)
    {
        $this->newLine();
        $this->line("<fg=green>📊 Menampilkan <fg=white>{$count}</fg> user" .
            ($count >= $limit ? " <fg=yellow>(limit reached)</fg>" : "") . "</>");
    }

    private function showNoResults($search)
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>🔍 TIDAK ADA HASIL DITEMUKAN</>" . str_repeat(' ', 27) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=yellow>║</> <fg=gray>Pencarian untuk: '{$search}' tidak menghasilkan hasil.</>   <fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Coba gunakan kata kunci yang berbeda atau kurangi filter.</> <fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showNoUsers()
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>📭 TIDAK ADA USER DITEMUKAN</>" . str_repeat(' ', 29) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Tidak ada user yang sesuai dengan kriteria filter.</>     <fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showError($message)
    {
        $this->newLine();
        $this->line("<fg=red>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=red>║</> <fg=white;options=bold>❌ GAGAL MENCARI USER</>" . str_repeat(' ', 35) . "<fg=red>║</>");
        $this->line("<fg=red>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=red>║</> <fg=white>{$message}</>" . str_repeat(' ', 54 - strlen(strip_tags($message))) . "<fg=red>║</>");
        $this->line("<fg=red>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function exportMode()
    {
        $format = $this->option('export');
        $role = $this->option('role');
        $limit = (int) $this->option('limit') ?: 1000;

        if (!in_array($format, ['json', 'csv'])) {
            $this->showError("Format export tidak valid. Gunakan: json atau csv");
            return 1;
        }

        $this->showSpinner("Mempersiapkan data untuk export...");
        $users = User::query()
            ->when($role, fn($q) => $q->where('role', $role))
            ->orderBy('name', 'asc')
            ->limit($limit)
            ->get();
        $this->hideSpinner();

        if ($users->isEmpty()) {
            $this->showNoUsers();
            return 0;
        }

        $filename = $this->exportData($users, $format);
        $this->showExportSuccess($filename, $users->count(), $format);

        return 0;
    }

    private function exportData($users, $format)
    {
        $timestamp = date('Y-m-d_H-i-s');
        $filename = "users_export_{$timestamp}.{$format}";

        if ($format === 'json') {
            $data = $users->map(function ($user) {
                return [
                    'id' => $user->id,
                    'name' => $user->name,
                    'email' => $user->email,
                    'role' => $user->role,
                    'email_verified_at' => $user->email_verified_at,
                    'created_at' => $user->created_at,
                    'updated_at' => $user->updated_at,
                ];
            })->toArray();

            file_put_contents($filename, json_encode($data, JSON_PRETTY_PRINT));
        } else {
            // CSV
            $handle = fopen($filename, 'w');
            fputcsv($handle, ['ID', 'Name', 'Email', 'Role', 'Email Verified', 'Created At', 'Updated At']);

            foreach ($users as $user) {
                fputcsv($handle, [
                    $user->id,
                    $user->name,
                    $user->email,
                    $user->role,
                    $user->email_verified_at?->toDateTimeString(),
                    $user->created_at->toDateTimeString(),
                    $user->updated_at->toDateTimeString(),
                ]);
            }
            fclose($handle);
        }

        return $filename;
    }

    private function showExportSuccess($filename, $count, $format)
    {
        $this->newLine();
        $this->line("<fg=green>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=green>║</> <fg=white;options=bold>💾 EXPORT BERHASIL</>" . str_repeat(' ', 40) . "<fg=green>║</>");
        $this->line("<fg=green>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=green>║</> <fg=cyan>File:</> <fg=white>{$filename}</>" . str_repeat(' ', 44 - strlen($filename)) . "<fg=green>║</>");
        $this->line("<fg=green>║</> <fg=cyan>Format:</> <fg=white>" . strtoupper($format) . "</>" . str_repeat(' ', 43) . "<fg=green>║</>");
        $this->line("<fg=green>║</> <fg=cyan>Records:</> <fg=white>{$count} users</>" . str_repeat(' ', 38) . "<fg=green>║</>");
        $this->line("<fg=green>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K"); // Clear line
    }

    private function truncate($string, $length)
    {
        if (strlen($string) <= $length) {
            return $string;
        }
        return substr($string, 0, $length - 3) . '...';
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan user:inspect --id=1` | Tampilkan detail user berdasarkan ID |
| `php artisan user:inspect --email=admin@domain.com` | Cari user berdasarkan email |
| `php artisan user:inspect --search="john" --role=admin --limit=20` | Filter dengan pencarian dan role |
| `php artisan user:inspect --role=guru --limit=50` | List user dengan role tertentu |
| `php artisan user:inspect --export=json --role=admin` | Export hasil ke format JSON |
| `php artisan user:inspect --export=csv --limit=1000` | Export hasil ke CSV |

---

# 💾 BACKUP COMMANDS

## BACKUP ALL DATA

##### Pertama Buat dulu file-nya:
```php
php artisan make:command BackupAllData
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use App\Exports\TeachersExport;
use App\Exports\ClassroomsExport;
use App\Exports\AbsencesExport;
use Illuminate\Console\Command;
use Maatwebsite\Excel\Facades\Excel;
use Mpdf\Mpdf;
use Illuminate\Support\Facades\Storage;

class BackupAllData extends Command
{
    protected $signature = 'backup:all
                            {type=excel : Tipe backup (excel/pdf/both)}
                            {--path=backups/ : Custom path untuk penyimpanan}
                            {--filename= : Custom nama file}
                            {--compress : Kompres file backup}
                            {--chunk-size=1000 : Ukuran chunk untuk data besar}';

    protected $description = 'Backup semua tabel ke Excel/PDF dengan progress tracking';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;
    private $startTime;
    private $backupFiles = [];

    public function handle()
    {
        $this->startTime = microtime(true);
        $this->showHeader();

        $type = $this->argument('type');
        $path = $this->option('path');
        $filename = $this->option('filename');
        $compress = $this->option('compress');

        // Validasi type
        if (!in_array($type, ['excel', 'pdf', 'both'])) {
            $this->showError("Type backup tidak valid. Gunakan: excel, pdf, atau both");
            return 1;
        }

        try {
            // Buat directory jika belum ada
            $this->ensureBackupDirectory($path);

            $results = [];

            if ($type === 'excel' || $type === 'both') {
                $results['excel'] = $this->backupExcel($path, $filename);
            }

            if ($type === 'pdf' || $type === 'both') {
                $results['pdf'] = $this->backupPdf($path, $filename);
            }

            if ($compress) {
                $results['compress'] = $this->compressBackup($path, $filename);
            }

            $this->showCompletion($results, $type, $compress);

            return 0;

        } catch (\Exception $e) {
            $this->showError("Backup gagal: " . $e->getMessage());
            return 1;
        }
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>💾 DATA BACKUP SYSTEM</>                                    <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Backup otomatis semua data ke format Excel/PDF</fg=gray>            <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        $this->line("\n<fg=white;options=bold>📋 TABEL YANG AKAN DIBACKUP:</>");
        $this->line("  <fg=cyan>•</> Teachers (Guru)");
        $this->line("  <fg=cyan>•</> Classrooms (Kelas)");
        $this->line("  <fg=cyan>•</> Absences (Absensi)");
    }

    private function ensureBackupDirectory($path)
    {
        $fullPath = storage_path("app/{$path}");
        if (!is_dir($fullPath)) {
            mkdir($fullPath, 0755, true);
            $this->line("<fg=green>✅</> Directory backup dibuat: <fg=gray>{$fullPath}</>");
        }
    }

    private function backupExcel($path, $customFilename = null)
    {
        $this->newLine();
        $this->line("<fg=white;options=bold>📊 MEMULAI BACKUP EXCEL:</>");

        $exports = [
            'teachers' => ['export' => new TeachersExport(), 'name' => 'Data Guru'],
            'classrooms' => ['export' => new ClassroomsExport(), 'name' => 'Data Kelas'],
            'absences' => ['export' => new AbsencesExport(), 'name' => 'Data Absensi'],
        ];

        $results = [];
        $timestamp = date('Y-m-d_H-i-s');

        foreach ($exports as $key => $exportData) {
            $filename = $customFilename ?
                "{$customFilename}_{$key}.xlsx" :
                "{$key}_backup_{$timestamp}.xlsx";

            $fullPath = "{$path}{$filename}";

            $this->showSpinner("Backup {$exportData['name']}...");

            try {
                Excel::store($exportData['export'], $fullPath, 'local');

                $fileSize = $this->getFileSize($fullPath);
                $this->hideSpinner();
                $this->line("<fg=green>✅</> <fg=cyan>{$exportData['name']}:</> <fg=white>{$filename}</> <fg=gray>({$fileSize})</>");

                $results[$key] = [
                    'filename' => $filename,
                    'size' => $fileSize,
                    'path' => $fullPath
                ];
                $this->backupFiles[] = $fullPath;

            } catch (\Exception $e) {
                $this->hideSpinner();
                $this->line("<fg=red>❌</> <fg=cyan>{$exportData['name']}:</> <fg=red>Gagal - {$e->getMessage()}</>");
                $results[$key] = ['error' => $e->getMessage()];
            }
        }

        return $results;
    }

    private function backupPdf($path, $customFilename = null)
    {
        $this->newLine();
        $this->line("<fg=white;options=bold>📄 MEMULAI BACKUP PDF:</>");

        $timestamp = date('Y-m-d_H-i-s');
        $filename = $customFilename ?
            "{$customFilename}_full.pdf" :
            "full_backup_{$timestamp}.pdf";

        $fullPath = "{$path}{$filename}";

        $this->showSpinner("Generating PDF report...");

        try {
            $mpdf = new Mpdf([
                'orientation' => 'P',
                'format' => 'A4',
                'margin_left' => 10,
                'margin_right' => 10,
                'margin_top' => 15,
                'margin_bottom' => 15,
                'margin_header' => 5,
                'margin_footer' => 5,
            ]);

            // Add custom header
            $mpdf->SetHTMLHeader('
                <div style="text-align: center; border-bottom: 1px solid #ddd; padding-bottom: 10px;">
                    <h2 style="color: #2c5282; margin: 0;">SISTEM BACKUP DATA</h2>
                    <p style="color: #666; margin: 5px 0;">Generated on: ' . date('Y-m-d H:i:s') . '</p>
                </div>
            ');

            // Add content
            $html = view('exports.pdf.all')->render();
            $mpdf->WriteHTML($html);

            $mpdf->Output(storage_path("app/{$fullPath}"), 'F');

            $fileSize = $this->getFileSize($fullPath);
            $this->hideSpinner();
            $this->line("<fg=green>✅</> <fg=cyan>PDF Report:</> <fg=white>{$filename}</> <fg=gray>({$fileSize})</>");

            $this->backupFiles[] = $fullPath;

            return [
                'filename' => $filename,
                'size' => $fileSize,
                'path' => $fullPath
            ];

        } catch (\Exception $e) {
            $this->hideSpinner();
            $this->line("<fg=red>❌</> <fg=cyan>PDF Report:</> <fg=red>Gagal - {$e->getMessage()}</>");
            return ['error' => $e->getMessage()];
        }
    }

    private function compressBackup($path, $customFilename = null)
    {
        $this->newLine();
        $this->line("<fg=white;options=bold>🗜️  KOMPRESI BACKUP:</>");

        if (empty($this->backupFiles)) {
            $this->line("<fg=yellow>⚠️</> <fg=gray>Tidak ada file untuk dikompresi</>");
            return null;
        }

        $timestamp = date('Y-m-d_H-i-s');
        $zipFilename = $customFilename ?
            "{$customFilename}_backup.zip" :
            "full_backup_{$timestamp}.zip";

        $fullZipPath = "{$path}{$zipFilename}";

        $this->showSpinner("Membuat file ZIP...");

        try {
            $zip = new \ZipArchive();
            if ($zip->open(storage_path("app/{$fullZipPath}"), \ZipArchive::CREATE) === TRUE) {
                foreach ($this->backupFiles as $file) {
                    if (Storage::exists($file)) {
                        $zip->addFile(storage_path("app/{$file}"), basename($file));
                    }
                }
                $zip->close();

                $zipSize = $this->getFileSize($fullZipPath);
                $this->hideSpinner();
                $this->line("<fg=green>✅</> <fg=cyan>ZIP Archive:</> <fg=white>{$zipFilename}</> <fg=gray>({$zipSize})</>");

                return [
                    'filename' => $zipFilename,
                    'size' => $zipSize,
                    'path' => $fullZipPath,
                    'files_count' => count($this->backupFiles)
                ];

            } else {
                throw new \Exception("Gagal membuat file ZIP");
            }

        } catch (\Exception $e) {
            $this->hideSpinner();
            $this->line("<fg=red>❌</> <fg=cyan>ZIP Archive:</> <fg=red>Gagal - {$e->getMessage()}</>");
            return ['error' => $e->getMessage()];
        }
    }

    private function getFileSize($path)
    {
        $size = Storage::size($path);
        return $this->formatBytes($size);
    }

    private function formatBytes($bytes, $precision = 2)
    {
        $units = ['B', 'KB', 'MB', 'GB', 'TB'];
        $bytes = max($bytes, 0);
        $pow = floor(($bytes ? log($bytes) : 0) / log(1024));
        $pow = min($pow, count($units) - 1);
        $bytes /= pow(1024, $pow);

        return round($bytes, $precision) . ' ' . $units[$pow];
    }

    private function showCompletion($results, $type, $compress)
    {
        $totalTime = number_format(microtime(true) - $this->startTime, 2);
        $successCount = 0;
        $errorCount = 0;

        // Count successes and errors
        foreach ($results as $resultType => $data) {
            if ($data && !isset($data['error'])) {
                if (is_array($data)) {
                    foreach ($data as $item) {
                        if (isset($item['error'])) {
                            $errorCount++;
                        } else {
                            $successCount++;
                        }
                    }
                } else {
                    $successCount++;
                }
            } elseif (isset($data['error'])) {
                $errorCount++;
            }
        }

        $this->newLine();
        $this->line("<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=green;options=bold>✅ BACKUP COMPLETE</>" . str_repeat(' ', 37) . "<fg=blue>║</>");
        $this->line("<fg=blue>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=blue>║</> <fg=white>Ringkasan:</>" . str_repeat(' ', 45) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=green>✅ {$successCount} berhasil</>  <fg=red>❌ {$errorCount} gagal</>" .
            str_repeat(' ', 25 - (strlen($successCount) + strlen($errorCount))) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=cyan>Type:</> <fg=white>" . strtoupper($type) . "</>" .
            str_repeat(' ', 42 - strlen($type)) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=cyan>Kompresi:</> " .
            ($compress ? "<fg=green>ENABLED</>" : "<fg=gray>DISABLED</>") .
            str_repeat(' ', 35) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=cyan>Waktu:</> <fg=white>{$totalTime}s</>" . str_repeat(' ', 38) . "<fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        // Show file locations
        $this->newLine();
        $this->line("<fg=white;options=bold>📁 FILE BACKUP:</>");
        foreach ($this->backupFiles as $file) {
            $this->line("  <fg=cyan>•</> <fg=gray>storage/app/{$file}</>");
        }

        // Quick actions
        $this->newLine();
        $this->line("<fg=gray>💡 Quick Actions:</>");
        $this->line("  <fg=cyan>php artisan backup:all excel --compress</>    <fg=gray># Backup Excel + kompresi</>");
        $this->line("  <fg=cyan>php artisan backup:all both --path=mybackup/</> <fg=gray># Both formats + custom path</>");
        $this->line("  <fg=cyan>php artisan backup:all pdf --filename=report</>  <fg=gray># PDF dengan custom name</>");
    }

    private function showError($message)
    {
        $this->newLine();
        $this->line("<fg=red>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=red>║</> <fg=white;options=bold>❌ BACKUP GAGAL</>" . str_repeat(' ', 40) . "<fg=red>║</>");
        $this->line("<fg=red>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=red>║</> <fg=white>{$message}</>" . str_repeat(' ', 54 - strlen(strip_tags($message))) . "<fg=red>║</>");
        $this->line("<fg=red>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K"); // Clear line
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan backup:all excel` | Backup data ke Excel |
| `php artisan backup:all pdf` | Backup data ke PDF |
| `php artisan backup:all both` | Backup ke kedua format |
| `php artisan backup:all excel --compress` | Backup Excel dengan kompresi ZIP |
| `php artisan backup:all both --path=mybackup/ --filename=report` | Custom path & filename |
| `php artisan backup:all excel --chunk-size=5000` | Optimasi untuk data besar |

---

# 🎯 QUICK REFERENCE BY CATEGORY

| Kategori | Command | Deskripsi |
|-----------|----------|------------|
| DEVELOPMENT | `project:serve` | Jalankan server development |
|  | `project:setup` | Setup project otomatis |
| USER MANAGEMENT | `user:create` | Buat user baru |
|  | `user:delete` | Hapus user |
|  | `user:inspect` | Lihat atau cari user |
| DATA MANAGEMENT | `backup:all` | Backup data ke Excel/PDF |

> ✨ Semua command dilengkapi dengan animasi profesional, error handling elegan, dan opsi fleksibel untuk semua kebutuhan development.

---

# 🧩 MODULE MANAGEMENT COMMANDS

## MAKE MODULE

##### Pertama Buat dulu file-nya:
```php
php artisan make:command MakeModuleCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\Artisan;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Str;

class MakeModuleCommand extends Command
{
    protected $signature = 'make:module 
                            {name : Nama modul}
                            {--level=advanced : Level CRUD (basic/advanced/premium)}
                            {--api : Buat resource API tanpa view}
                            {--force : Timpa file yang sudah ada}';

    protected $description = 'Generate satu modul lengkap (Model, Controller, Migration, Request, Resource, dan View)';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;

    public function handle()
    {
        $name = Str::studly($this->argument('name'));
        $level = $this->option('level');
        $isApi = $this->option('api');
        $force = $this->option('force');

        $this->showHeader($name, $level, $isApi);

        if (!in_array($level, ['basic', 'advanced', 'premium'])) {
            $this->showError("Level tidak valid. Pilih: basic, advanced, atau premium");
            return 1;
        }

        try {
            $results = [];

            // 1. Model + Migration
            $results['model'] = $this->createModel($name, $level);

            // 2. Controller berdasarkan level
            $results['controller'] = $this->createController($name, $level, $isApi);

            // 3. Request (advanced & premium)
            if (in_array($level, ['advanced', 'premium'])) {
                $results['request'] = $this->createRequest($name, $level);
            }

            // 4. Resource/Collection (advanced & premium)
            if (in_array($level, ['advanced', 'premium'])) {
                $results['resource'] = $this->createResource($name, $level);
            }

            // 5. Service & Repository (premium only)
            if ($level === 'premium') {
                $results['service'] = $this->createService($name);
                $results['repository'] = $this->createRepository($name);
                $results['interface'] = $this->createInterface($name);
            }

            // 6. Views (jika bukan API)
            if (!$isApi) {
                $results['views'] = $this->createViews($name, $level);
            }

            // 7. Routes
            $results['routes'] = $this->createRoutes($name, $isApi, $level);

            // 8. Migration customization
            $results['migration'] = $this->customizeMigration($name, $level);

            $this->showCompletion($results, $name, $level, $isApi);

            return 0;

        } catch (\Exception $e) {
            $this->showError("Gagal membuat modul: " . $e->getMessage());
            return 1;
        }
    }

    private function showHeader($name, $level, $isApi)
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>🏗️  MODULE GENERATOR</>                                      <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Generate CRUD module dengan architecture yang scalable</fg=gray>   <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        $this->line("\n<fg=white;options=bold>📋 SPESIFIKASI MODUL:</>");
        $this->line("  <fg=cyan>•</> Nama: <fg=white>{$name}</>");
        $this->line("  <fg=cyan>•</> Level: <fg=" .
            (($level === 'basic') ? 'yellow' : (($level === 'advanced') ? 'green' : 'magenta')) .
            ">" . strtoupper($level) . "</>");
        $this->line("  <fg=cyan>•</> Type: <fg=white>" . ($isApi ? 'API Resource' : 'Web + Views') . "</>");
    }

    private function createModel($name, $level)
    {
        $this->showSpinner("Membuat Model & Migration...");

        $modelCommand = "make:model {$name} -m";
        if ($level === 'premium') {
            $modelCommand .= " --all";
        }

        Artisan::call($modelCommand);
        $this->hideSpinner();

        $this->line("<fg=green>✅</> <fg=cyan>Model:</> <fg=white>{$name}.php</>");
        $this->line("<fg=green>✅</> <fg=cyan>Migration:</> <fg=white>create_" . Str::snake(Str::plural($name)) . "_table.php</>");

        return ['model' => "app/Models/{$name}.php", 'migration' => 'database/migrations/*'];
    }

    private function createController($name, $level, $isApi)
    {
        $this->showSpinner("Membuat Controller...");

        $controllerName = "{$name}Controller";
        $stubPath = $this->getControllerStub($level, $isApi);

        if ($stubPath && File::exists($stubPath)) {
            // Custom controller dengan stub
            $controllerContent = $this->generateFromStub($stubPath, [
                '{{namespace}}' => 'App\Http\Controllers',
                '{{modelNamespace}}' => 'App\Models\\' . $name,
                '{{model}}' => $name,
                '{{modelVariable}}' => Str::camel($name),
                '{{modelPlural}}' => Str::pluralStudly($name),
                '{{modelPluralVariable}}' => Str::camel(Str::plural($name)),
                '{{viewPath}}' => Str::snake($name),
                '{{requestNamespace}}' => 'App\Http\Requests\\' . $name . 'Request',
                '{{resourceNamespace}}' => 'App\Http\Resources\\' . $name . 'Resource',
            ]);

            $controllerPath = app_path("Http/Controllers/{$controllerName}.php");
            File::ensureDirectoryExists(dirname($controllerPath));
            File::put($controllerPath, $controllerContent);

        } else {
            // Fallback ke artisan command
            $controllerCommand = $isApi
                ? "make:controller {$controllerName} --api --model={$name}"
                : "make:controller {$controllerName} --resource --model={$name}";
            Artisan::call($controllerCommand);
        }

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Controller:</> <fg=white>{$controllerName}.php</> <fg=gray>({$level} level)</>");

        return $controllerName;
    }

    private function createRequest($name, $level)
    {
        $this->showSpinner("Membuat Form Request...");

        Artisan::call("make:request {$name}Request");

        // Customize request based on level
        $requestPath = app_path("Http/Requests/{$name}Request.php");
        if (File::exists($requestPath)) {
            $requestContent = File::get($requestPath);

            if ($level === 'premium') {
                // Enhanced validation rules
                $rules = $this->generatePremiumValidationRules($name);
                $requestContent = str_replace(
                    "return [\n            //\n        ];",
                    "return [\n{$rules}\n        ];",
                    $requestContent
                );
            }

            File::put($requestPath, $requestContent);
        }

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Request:</> <fg=white>{$name}Request.php</>");

        return "app/Http/Requests/{$name}Request.php";
    }

    private function createResource($name, $level)
    {
        $this->showSpinner("Membuat Resource...");

        Artisan::call("make:resource {$name}Resource");

        if ($level === 'premium') {
            Artisan::call("make:resource {$name}Collection");
        }

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Resource:</> <fg=white>{$name}Resource.php</>");
        if ($level === 'premium') {
            $this->line("<fg=green>✅</> <fg=cyan>Collection:</> <fg=white>{$name}Collection.php</>");
        }

        return "app/Http/Resources/{$name}Resource.php";
    }

    private function createService($name)
    {
        $this->showSpinner("Membuat Service Layer...");

        $servicePath = app_path("Services/{$name}Service.php");
        File::ensureDirectoryExists(dirname($servicePath));

        $serviceContent = $this->generateFromStub(__DIR__ . '/Stubs/service.stub', [
            '{{namespace}}' => 'App\Services',
            '{{model}}' => $name,
            '{{modelNamespace}}' => 'App\Models\\' . $name,
            '{{repositoryInterfaceNamespace}}' => 'App\Repositories\\' . $name . 'RepositoryInterface',
            '{{modelVariable}}' => Str::camel($name),
            '{{modelPluralVariable}}' => Str::camel(Str::plural($name)),
        ]);

        File::put($servicePath, $serviceContent);
        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Service:</> <fg=white>{$name}Service.php</>");

        return "app/Services/{$name}Service.php";
    }

    private function createRepository($name)
    {
        $this->showSpinner("Membuat Repository Layer...");

        $repositoryPath = app_path("Repositories/{$name}Repository.php");
        $interfacePath = app_path("Repositories/{$name}RepositoryInterface.php");

        File::ensureDirectoryExists(dirname($repositoryPath));

        // Repository Interface
        $interfaceContent = $this->generateFromStub(__DIR__ . '/Stubs/repository-interface.stub', [
            '{{namespace}}' => 'App\Repositories',
            '{{model}}' => $name,
            '{{modelNamespace}}' => 'App\Models\\' . $name,
        ]);
        File::put($interfacePath, $interfaceContent);

        // Repository Implementation
        $repositoryContent = $this->generateFromStub(__DIR__ . '/Stubs/repository.stub', [
            '{{namespace}}' => 'App\Repositories',
            '{{model}}' => $name,
            '{{modelNamespace}}' => 'App\Models\\' . $name,
            '{{interface}}' => $name . 'RepositoryInterface',
            '{{modelVariable}}' => Str::camel($name),
            '{{modelPluralVariable}}' => Str::camel(Str::plural($name)),
        ]);
        File::put($repositoryPath, $repositoryContent);

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Repository:</> <fg=white>{$name}Repository.php</>");
        $this->line("<fg=green>✅</> <fg=cyan>Interface:</> <fg=white>{$name}RepositoryInterface.php</>");

        return [
            'repository' => "app/Repositories/{$name}Repository.php",
            'interface' => "app/Repositories/{$name}RepositoryInterface.php"
        ];
    }

    private function createInterface($name)
    {
        // Interface sudah dibuat di createRepository
        return "app/Repositories/{$name}RepositoryInterface.php";
    }

    private function createViews($name, $level)
    {
        $this->showSpinner("Membuat Views...");

        $viewDir = resource_path("views/" . Str::snake($name));
        File::ensureDirectoryExists($viewDir);

        $views = ['index', 'create', 'edit', 'show'];
        foreach ($views as $view) {
            $viewFile = "{$viewDir}/{$view}.blade.php";
            $viewContent = $this->generateViewContent($name, $view, $level);
            File::put($viewFile, $viewContent);
        }

        // Layout component untuk premium
        if ($level === 'premium') {
            $componentDir = resource_path("views/components/{$name}");
            File::ensureDirectoryExists($componentDir);
            File::put("{$componentDir}/form.blade.php", $this->generateFormComponent($name));
        }

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Views:</> <fg=white>resources/views/" . Str::snake($name) . "/</>");

        return $viewDir;
    }

    private function createRoutes($name, $isApi, $level)
    {
        $this->showSpinner("Menambahkan Routes...");

        $routeName = Str::kebab(Str::plural($name));
        $controller = "{$name}Controller";

        if ($isApi) {
            $routeFile = base_path('routes/api.php');
            $routeContent = "Route::apiResource('{$routeName}', \\App\\Http\\Controllers\\{$controller}::class);";
        } else {
            $routeFile = base_path('routes/web.php');
            $routeContent = "Route::resource('{$routeName}', \\App\\Http\\Controllers\\{$controller}::class);";
        }

        // Tambahkan route ke file
        File::append($routeFile, "\n{$routeContent}\n");

        $this->hideSpinner();
        $this->line("<fg=green>✅</> <fg=cyan>Routes:</> <fg=white>{$routeName}</> → <fg=gray>{$controller}</>");

        return $routeContent;
    }

    private function customizeMigration($name, $level)
    {
        // Find the latest migration file
        $migrationFiles = File::files(database_path('migrations'));
        $latestMigration = null;

        foreach ($migrationFiles as $file) {
            if (str_contains($file->getFilename(), 'create_' . Str::snake(Str::plural($name)) . '_table')) {
                $latestMigration = $file->getPathname();
                break;
            }
        }

        if ($latestMigration && $level === 'premium') {
            $migrationContent = File::get($latestMigration);
            // Add premium fields (timestamps, soft deletes, etc.)
            if (!str_contains($migrationContent, '$table->timestamps();')) {
                $migrationContent = str_replace(
                    '$table->id();',
                    '$table->id();' . "\n            " . '$table->timestamps();',
                    $migrationContent
                );
            }
            File::put($latestMigration, $migrationContent);
        }

        return $latestMigration;
    }

    private function getControllerStub($level, $isApi)
    {
        $stubName = $isApi ? 'api-controller' : 'web-controller';
        $stubLevel = $level === 'premium' ? 'premium' : ($level === 'advanced' ? 'advanced' : 'basic');

        return __DIR__ . "/Stubs/controllers/{$stubLevel}-{$stubName}.stub";
    }

    private function generateFromStub($stubPath, $replacements)
    {
        if (!File::exists($stubPath)) {
            // Fallback content jika stub tidak ada
            return "<?php\n\n// Auto-generated module file\n// Replacements: " . implode(', ', array_keys($replacements));
        }

        $content = File::get($stubPath);
        return str_replace(array_keys($replacements), array_values($replacements), $content);
    }

    private function generatePremiumValidationRules($name)
    {
        $rules = [
            'name' => "'required|string|max:255'",
            'email' => "'required|email|unique:" . Str::snake(Str::plural($name)) . ",email'",
            'description' => "'nullable|string'",
            'status' => "'required|in:active,inactive'",
        ];

        $rulesString = '';
        foreach ($rules as $field => $rule) {
            $rulesString .= "            '{$field}' => {$rule},\n";
        }

        return $rulesString;
    }

    private function generateViewContent($name, $view, $level)
    {
        $viewTitle = ucfirst($view) . ' ' . $name;

        if ($level === 'premium') {
            return <<<HTML
@extends('layouts.app')

@section('title', '{$viewTitle}')

@section('content')
    <div class="container-fluid">
        <div class="row">
            <div class="col-12">
                <div class="card">
                    <div class="card-header">
                        <h3 class="card-title">{$viewTitle}</h3>
                        <div class="card-tools">
                            @if('{$view}' === 'index')
                                <a href="{{ route('" . Str::kebab(Str::plural($name)) . ".create') }}" class="btn btn-primary">
                                    <i class="fas fa-plus"></i> Create New
                                </a>
                            @endif
                        </div>
                    </div>
                    <div class="card-body">
                        <!-- {$view} content for {$name} -->
                        <p>Auto-generated {$level} level view for {$name} module.</p>
                    </div>
                </div>
            </div>
        </div>
    </div>
@endsection
HTML;
        }

        return "<h1>{$viewTitle}</h1>\n<p>Auto-generated view for {$name} module.</p>";
    }

    private function generateFormComponent($name)
    {
        return <<<HTML
<div class="form-group">
    <label for="name">Name</label>
    <input type="text" name="name" id="name" class="form-control" value="{{ old('name', \${$name}->name ?? '') }}">
    @error('name')
        <span class="text-danger">{{ \$message }}</span>
    @enderror
</div>
HTML;
    }

    private function showCompletion($results, $name, $level, $isApi)
    {
        $totalFiles = count(array_filter($results, function ($item) {
            return $item !== null;
        }));

        $this->newLine();
        $this->line("<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=green;options=bold>✅ MODULE GENERATION COMPLETE</>" . str_repeat(' ', 24) . "<fg=blue>║</>");
        $this->line("<fg=blue>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=blue>║</> <fg=white>Modul:</> <fg=cyan>{$name}</>" . str_repeat(' ', 44 - strlen($name)) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=white>Level:</> <fg=" .
            (($level === 'basic') ? 'yellow' : (($level === 'advanced') ? 'green' : 'magenta')) .
            ">" . strtoupper($level) . "</>" . str_repeat(' ', 41 - strlen($level)) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=white>Files Created:</> <fg=cyan>{$totalFiles}</>" . str_repeat(' ', 33) . "<fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        $this->newLine();
        $this->line("<fg=white;options=bold>📁 FILE STRUCTURE:</>");

        $structure = [
            'Models' => ["{$name}.php"],
            'Controllers' => ["{$name}Controller.php"],
        ];

        if (in_array($level, ['advanced', 'premium'])) {
            $structure['Requests'] = ["{$name}Request.php"];
            $structure['Resources'] = ["{$name}Resource.php"];
            if ($level === 'premium') {
                $structure['Resources'][] = "{$name}Collection.php";
            }
        }

        if ($level === 'premium') {
            $structure['Services'] = ["{$name}Service.php"];
            $structure['Repositories'] = ["{$name}Repository.php", "{$name}RepositoryInterface.php"];
        }

        if (!$isApi) {
            $structure['Views'] = [Str::snake($name) . "/*.blade.php"];
        }

        foreach ($structure as $folder => $files) {
            $this->line("  <fg=cyan>📁 {$folder}/</>");
            foreach ($files as $file) {
                $this->line("    <fg=gray>📄 {$file}</>");
            }
        }

        $this->newLine();
        $this->line("<fg=gray>💡 Next Steps:</>");
        $routeName = Str::kebab(Str::plural($name));
        $this->line("  <fg=cyan>1.</> Customize migration: <fg=gray>database/migrations/*_{$routeName}_table.php</>");
        $this->line("  <fg=cyan>2.</> Run migration: <fg=gray>php artisan migrate</>");
        $this->line("  <fg=cyan>3.</> Access module: <fg=gray>" . ($isApi ? "/api/{$routeName}" : "/{$routeName}") . "</>");

        $this->newLine();
        $this->line("<fg=gray>🚀 Quick Commands:</>");
        $this->line("  <fg=cyan>php artisan make:module {$name} --level=basic</>     <fg=gray># Basic CRUD</>");
        $this->line("  <fg=cyan>php artisan make:module {$name} --level=advanced</>  <fg=gray># + Request & Resource</>");
        $this->line("  <fg=cyan>php artisan make:module {$name} --level=premium</>   <fg=gray># + Service & Repository</>");
    }

    private function showError($message)
    {
        $this->newLine();
        $this->line("<fg=red>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=red>║</> <fg=white;options=bold>❌ MODULE GENERATION FAILED</>" . str_repeat(' ', 29) . "<fg=red>║</>");
        $this->line("<fg=red>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=red>║</> <fg=white>{$message}</>" . str_repeat(' ', 54 - strlen(strip_tags($message))) . "<fg=red>║</>");
        $this->line("<fg=red>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K"); // Clear line
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan make:module {name} --level=basic` | Buat modul dasar |
| `php artisan make:module {name} --level=advanced` | Buat modul tingkat lanjut |
| `php artisan make:module {name} --level=premium` | Buat modul lengkap dengan fitur premium |

---

## DELETE MODULE

##### Pertama Buat dulu file-nya:
```php
php artisan make:command DeleteModuleCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Str;

class DeleteModuleCommand extends Command
{
    protected $signature = 'delete:module 
                            {name : Nama modul yang akan dihapus}
                            {--force : Skip konfirmasi penghapusan}
                            {--dry-run : Tampilkan file yang akan dihapus tanpa eksekusi}
                            {--keep-migration : Jangan hapus file migration}';

    protected $description = 'Hapus seluruh file modul (Model, Controller, Request, Resource, View, Service, Repository dan route) yang dibuat oleh make:module';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;
    private $deletedFiles = [];
    private $totalSize = 0;

    public function handle()
    {
        $name = Str::studly($this->argument('name'));
        $dryRun = $this->option('dry-run');
        $keepMigration = $this->option('keep-migration');

        $this->showHeader($name, $dryRun);

        if (!$dryRun && !$this->option('force')) {
            if (!$this->confirmWithStyle("Yakin ingin menghapus SEMUA file modul {$name}?")) {
                $this->showCancellation();
                return 0;
            }
        }

        try {
            $filesToDelete = $this->scanModuleFiles($name);

            if ($dryRun) {
                return $this->showDryRun($filesToDelete, $name);
            }

            $results = $this->deleteModuleFiles($filesToDelete, $name, $keepMigration);
            $this->showCompletion($results, $name);

            return 0;

        } catch (\Exception $e) {
            $this->showError("Gagal menghapus modul: " . $e->getMessage());
            return 1;
        }
    }

    private function showHeader($name, $dryRun)
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=red;options=bold>🗑️  MODULE DESTRUCTOR</>                                    <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Hapus seluruh file modul yang dibuat oleh make:module</fg=gray>    <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        $mode = $dryRun ? "<fg=yellow>DRY RUN</>" : "<fg=red>DESTRUCTIVE</>";
        $this->line("\n<fg=white;options=bold>📋 INFORMASI PENGHAPUSAN:</>");
        $this->line("  <fg=cyan>•</> Modul: <fg=white>{$name}</>");
        $this->line("  <fg=cyan>•</> Mode: {$mode}");
        $this->line("  <fg=cyan>•</> Scope: <fg=red>Semua file terkait modul</>");
    }

    private function scanModuleFiles($name)
    {
        $snake = Str::snake($name);
        $plural = Str::pluralStudly($name);
        $files = [];

        $this->showSpinner("Scanning file modul...");

        // 1. Model
        $files[] = app_path("Models/{$name}.php");

        // 2. Controller
        $files[] = app_path("Http/Controllers/{$name}Controller.php");

        // 3. Request
        $files[] = app_path("Http/Requests/{$name}Request.php");

        // 4. Resource & Collection
        $files[] = app_path("Http/Resources/{$name}Resource.php");
        $files[] = app_path("Http/Resources/{$name}Collection.php");

        // 5. Service (Premium Level)
        $files[] = app_path("Services/{$name}Service.php");

        // 6. Repository & Interface (Premium Level)
        $files[] = app_path("Repositories/{$name}Repository.php");
        $files[] = app_path("Repositories/{$name}RepositoryInterface.php");

        // 7. Views
        $viewDir = resource_path("views/{$snake}");
        if (File::exists($viewDir)) {
            $viewFiles = File::allFiles($viewDir);
            foreach ($viewFiles as $file) {
                $files[] = $file->getPathname();
            }
            $files[] = $viewDir; // Directory itself
        }

        // 8. View Components (Premium Level)
        $componentDir = resource_path("views/components/{$name}");
        if (File::exists($componentDir)) {
            $componentFiles = File::allFiles($componentDir);
            foreach ($componentFiles as $file) {
                $files[] = $file->getPathname();
            }
            $files[] = $componentDir;
        }

        // 9. Migration (unless kept)
        $migrationPattern = '*_create_' . Str::snake($plural) . '_table.php';
        $migrations = File::glob(database_path("migrations/{$migrationPattern}"));
        $files = array_merge($files, $migrations);

        // Also check for other migration patterns
        $altMigrationPattern = '*_create_' . Str::snake($name) . '_table.php';
        $altMigrations = File::glob(database_path("migrations/{$altMigrationPattern}"));
        $files = array_merge($files, $altMigrations);

        $this->hideSpinner();

        // Filter hanya file yang benar-benar ada
        $existingFiles = array_filter($files, function ($file) {
            return File::exists($file) || (is_string($file) && File::isDirectory($file));
        });

        return array_values($existingFiles);
    }

    private function deleteModuleFiles($files, $name, $keepMigration)
    {
        $snake = Str::snake($name);
        $plural = Str::pluralStudly($name);

        $results = [
            'deleted' => [],
            'skipped' => [],
            'errors' => []
        ];

        $this->newLine();
        $this->line("<fg=white;options=bold>🗑️  PROSES PENGHAPUSAN:</>");

        foreach ($files as $file) {
            $relativePath = str_replace(base_path() . '/', '', $file);

            // Skip migration jika diminta
            if ($keepMigration && str_contains($file, 'migrations')) {
                $results['skipped'][] = $relativePath;
                $this->line("<fg=yellow>⏭️</> <fg=cyan>Migration:</> <fg=gray>{$relativePath}</> <fg=yellow>(dipertahankan)</>");
                continue;
            }

            $this->showSpinner("Menghapus {$relativePath}...");

            try {
                if (File::isDirectory($file)) {
                    // Hapus directory
                    if (File::deleteDirectory($file)) {
                        $this->hideSpinner();
                        $this->line("<fg=red>🗂️</> <fg=cyan>Directory:</> <fg=white>{$relativePath}</>");
                        $results['deleted'][] = $relativePath;
                    }
                } else {
                    // Hapus file
                    $fileSize = File::exists($file) ? File::size($file) : 0;
                    if (File::delete($file)) {
                        $this->hideSpinner();
                        $fileIcon = $this->getFileIcon($relativePath);
                        $sizeInfo = $fileSize > 0 ? " <fg=gray>(" . $this->formatBytes($fileSize) . ")</>" : "";
                        $this->line("<fg=red>{$fileIcon}</> <fg=cyan>" . $this->getFileType($relativePath) . ":</> <fg=white>{$relativePath}</>{$sizeInfo}");
                        $results['deleted'][] = $relativePath;
                        $this->totalSize += $fileSize;
                    }
                }
            } catch (\Exception $e) {
                $this->hideSpinner();
                $this->line("<fg=red>❌</> <fg=cyan>Error:</> <fg=white>{$relativePath}</> <fg=red>- {$e->getMessage()}</>");
                $results['errors'][] = $relativePath;
            }
        }

        // Hapus route dari file route
        $routeResults = $this->removeRoutes($name);
        $results['routes'] = $routeResults;

        return $results;
    }

    private function removeRoutes($name)
    {
        $plural = Str::pluralStudly($name);
        $routeName = Str::kebab($plural);
        $routeFiles = [
            'web' => base_path('routes/web.php'),
            'api' => base_path('routes/api.php')
        ];

        $results = [];

        foreach ($routeFiles as $type => $routeFile) {
            if (File::exists($routeFile)) {
                $content = File::get($routeFile);
                $originalLines = count(explode("\n", $content));

                // Pattern untuk berbagai jenis route
                $patterns = [
                    "/Route::resource\\(['\"]{$routeName}['\"].*?;\n?/m",
                    "/Route::apiResource\\(['\"]{$routeName}['\"].*?;\n?/m",
                    "/Route::get\\(['\"]{$routeName}.*?;\n?/m",
                    "/Route::post\\(['\"]{$routeName}.*?;\n?/m",
                    "/Route::put\\(['\"]{$routeName}.*?;\n?/m",
                    "/Route::delete\\(['\"]{$routeName}.*?;\n?/m",
                ];

                $newContent = $content;
                foreach ($patterns as $pattern) {
                    $newContent = preg_replace($pattern, '', $newContent);
                }

                // Hapus baris kosong berlebihan
                $newContent = preg_replace("/\n{3,}/", "\n\n", $newContent);

                if ($newContent !== $content) {
                    File::put($routeFile, trim($newContent) . "\n");
                    $newLines = count(explode("\n", $newContent));
                    $removedLines = $originalLines - $newLines;

                    $results[$type] = [
                        'removed' => true,
                        'lines_removed' => $removedLines,
                        'route_name' => $routeName
                    ];

                    $this->line("<fg=red>🛣️</> <fg=cyan>Routes:</> <fg=white>{$type}.php</> <fg=gray>({$removedLines} lines removed)</>");
                }
            }
        }

        return $results;
    }

    private function showDryRun($files, $name)
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>🔍 DRY RUN - FILE YANG AKAN DIHAPUS</>" . str_repeat(' ', 19) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>╠══════════════════════════════════════════════════════════════╣</>");

        $totalSize = 0;
        foreach ($files as $file) {
            $relativePath = str_replace(base_path() . '/', '', $file);
            $fileSize = File::exists($file) ? File::size($file) : 0;
            $totalSize += $fileSize;

            $fileIcon = File::isDirectory($file) ? '🗂️' : $this->getFileIcon($relativePath);
            $sizeInfo = $fileSize > 0 ? " <fg=gray>(" . $this->formatBytes($fileSize) . ")</>" : "";

            $this->line("<fg=yellow>║</> {$fileIcon} <fg=white>{$relativePath}</>{$sizeInfo}" .
                str_repeat(' ', 55 - strlen($relativePath) - strlen($sizeInfo)) . "<fg=yellow>║</>");
        }

        $this->line("<fg=yellow>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=yellow>║</> <fg=white>Total: " . count($files) . " files</> <fg=gray>(" . $this->formatBytes($totalSize) . ")</>" .
            str_repeat(' ', 30) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");

        $this->newLine();
        $this->line("<fg=gray>💡 Untuk benar-benar menghapus, jalankan tanpa --dry-run</>");

        return 0;
    }

    private function showCompletion($results, $name)
    {
        $deletedCount = count($results['deleted'] ?? []);
        $skippedCount = count($results['skipped'] ?? []);
        $errorCount = count($results['errors'] ?? []);
        $routeCount = count(array_filter($results['routes'] ?? [], fn($r) => $r['removed']));

        $this->newLine();
        $this->line("<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=green;options=bold>✅ MODULE DELETION COMPLETE</>" . str_repeat(' ', 29) . "<fg=blue>║</>");
        $this->line("<fg=blue>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=blue>║</> <fg=white>Ringkasan:</>" . str_repeat(' ', 45) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=red>🗑️ {$deletedCount} dihapus</>  " .
            "<fg=yellow>⏭️ {$skippedCount} dilewati</>  " .
            "<fg=red>❌ {$errorCount} error</>" .
            str_repeat(' ', 20 - (strlen($deletedCount) + strlen($skippedCount) + strlen($errorCount))) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=cyan>Routes:</> <fg=white>{$routeCount} file routes dibersihkan</>" . str_repeat(' ', 20) . "<fg=blue>║</>");
        $this->line("<fg=blue>║</>   <fg=cyan>Space freed:</> <fg=white>" . $this->formatBytes($this->totalSize) . "</>" . str_repeat(' ', 30) . "<fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        if ($errorCount > 0) {
            $this->newLine();
            $this->line("<fg=yellow>⚠️  Beberapa file gagal dihapus. Mungkin sedang digunakan atau tidak ada izin.</>");
        }

        $this->newLine();
        $this->line("<fg=gray>💡 Jangan lupa untuk:</>");
        $this->line("  <fg=cyan>1.</> Hapus manual dependency di Composer jika ada");
        $this->line("  <fg=cyan>2.</> Rollback migration jika perlu: <fg=gray>php artisan migrate:rollback</>");
        $this->line("  <fg=cyan>3.</> Clear cache: <fg=gray>php artisan optimize:clear</>");
    }

    private function showCancellation()
    {
        $this->newLine();
        $this->line("<fg=yellow>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=yellow>║</> <fg=white;options=bold>⏹️  PENGHAPUSAN DIBATALKAN</>" . str_repeat(' ', 30) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>║</> <fg=gray>Tidak ada file yang dihapus.</fg=gray>" . str_repeat(' ', 28) . "<fg=yellow>║</>");
        $this->line("<fg=yellow>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function showError($message)
    {
        $this->newLine();
        $this->line("<fg=red>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=red>║</> <fg=white;options=bold>❌ PENGHAPUSAN GAGAL</>" . str_repeat(' ', 37) . "<fg=red>║</>");
        $this->line("<fg=red>╠══════════════════════════════════════════════════════════════╣</>");
        $this->line("<fg=red>║</> <fg=white>{$message}</>" . str_repeat(' ', 54 - strlen(strip_tags($message))) . "<fg=red>║</>");
        $this->line("<fg=red>╚══════════════════════════════════════════════════════════════╝</>");
    }

    private function getFileIcon($path)
    {
        return match (true) {
            str_contains($path, 'Controller') => '🎮',
            str_contains($path, 'Model') => '🏛️',
            str_contains($path, 'Request') => '📋',
            str_contains($path, 'Resource') => '📦',
            str_contains($path, 'Service') => '⚙️',
            str_contains($path, 'Repository') => '💾',
            str_contains($path, 'migrations') => '📊',
            str_contains($path, 'views/') => '🎨',
            str_contains($path, '.blade.php') => '🔹',
            default => '📄'
        };
    }

    private function getFileType($path)
    {
        return match (true) {
            str_contains($path, 'Controller') => 'Controller',
            str_contains($path, 'Model') => 'Model',
            str_contains($path, 'Request') => 'Request',
            str_contains($path, 'Resource') => 'Resource',
            str_contains($path, 'Service') => 'Service',
            str_contains($path, 'Repository') => 'Repository',
            str_contains($path, 'migrations') => 'Migration',
            str_contains($path, 'views/') && !str_contains($path, '.') => 'View Dir',
            str_contains($path, '.blade.php') => 'View',
            default => 'File'
        };
    }

    private function formatBytes($bytes, $precision = 2)
    {
        $units = ['B', 'KB', 'MB', 'GB', 'TB'];
        $bytes = max($bytes, 0);
        $pow = floor(($bytes ? log($bytes) : 0) / log(1024));
        $pow = min($pow, count($units) - 1);
        $bytes /= pow(1024, $pow);

        return round($bytes, $precision) . ' ' . $units[$pow];
    }

    private function confirmWithStyle($question)
    {
        return $this->confirm("<fg=red>❓ {$question}</>", false);
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K"); // Clear line
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan delete:module Product --dry-run` | Simulasi penghapusan (tanpa eksekusi) |
| `php artisan delete:module Product --keep-migration` | Hapus modul tapi simpan migrasi |
| `php artisan delete:module Product --force` | Force delete tanpa konfirmasi |
| `php artisan delete:module Product` | Hapus modul dengan konfirmasi |
| `php artisan delete:module Product --force --keep-migration` | Hapus tanpa konfirmasi & simpan migrasi |

---

# 🩺 DOCTOR CHECK-UP

##### Pertama Buat dulu file-nya:
```php
php artisan make:command ProjectDoctorCommand
```

##### Kode-nya:
```vscode
<?php

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;
use Illuminate\Support\Facades\File;
use Illuminate\Support\Facades\Artisan;
use Symfony\Component\Process\Process;
use Exception;

class ProjectDoctorCommand extends Command
{
    protected $signature = 'project:doctor
                            {--fix : Otomatis perbaiki masalah yang ditemukan}
                            {--skip-db : Lewat pengecekan database}';

    protected $description = 'Cek kesehatan sistem Laravel (env, storage, DB, dependency, key, versi, dll)';

    private $spinnerChars = ['⠋', '⠙', '⠹', '⠸', '⠼', '⠴', '⠦', '⠧', '⠇', '⠏'];
    private $spinnerIndex = 0;
    private $checkResults = [];
    private $fixableIssues = [];

    public function handle()
    {
        $this->showHeader();

        $results = $this->runSystemChecks();
        $this->showResults($results);

        if ($this->option('fix')) {
            $this->autoFixIssues();
        }

        return $this->generateExitCode();
    }

    private function showHeader()
    {
        $this->line("\n<fg=blue>╔══════════════════════════════════════════════════════════════╗</>");
        $this->line("<fg=blue>║</> <fg=cyan;options=bold>🏥 LARAVEL PROJECT DOCTOR</>                                  <fg=blue>║</>");
        $this->line("<fg=blue>║</> <fg=gray>Diagnostic tool untuk kesehatan sistem Laravel</fg=gray>           <fg=blue>║</>");
        $this->line("<fg=blue>╚══════════════════════════════════════════════════════════════╝</>");

        $this->line("\n<fg=white;options=bold>🔍 MENJALANKAN DIAGNOSTIC CHECK...</>");
    }

    private function runSystemChecks()
    {
        $checks = [
            'environment' => [
                'label' => 'Environment Configuration',
                'check' => [$this, 'checkEnvironment'],
                'fix' => [$this, 'fixEnvironment'],
            ],
            'app_key' => [
                'label' => 'Application Key',
                'check' => [$this, 'checkAppKey'],
                'fix' => [$this, 'fixAppKey'],
            ],
            'database' => [
                'label' => 'Database Connection',
                'check' => [$this, 'checkDatabase'],
                'fix' => [$this, 'fixDatabase'],
            ],
            'storage' => [
                'label' => 'Storage Permissions',
                'check' => [$this, 'checkStoragePermissions'],
                'fix' => [$this, 'fixStoragePermissions'],
            ],
            'bootstrap_cache' => [
                'label' => 'Bootstrap Cache Permissions',
                'check' => [$this, 'checkBootstrapCache'],
                'fix' => [$this, 'fixBootstrapCache'],
            ],
            'composer' => [
                'label' => 'Composer Dependencies',
                'check' => [$this, 'checkComposer'],
                'fix' => [$this, 'fixComposer'],
            ],
            'node' => [
                'label' => 'Node.js & NPM',
                'check' => [$this, 'checkNode'],
                'fix' => [$this, 'fixNode'],
            ],
            'vite' => [
                'label' => 'Vite Configuration',
                'check' => [$this, 'checkVite'],
                'fix' => [$this, 'fixVite'],
            ],
            'php_version' => [
                'label' => 'PHP Version',
                'check' => [$this, 'checkPhpVersion'],
                'fix' => null,
            ],
            'cache' => [
                'label' => 'Application Cache',
                'check' => [$this, 'checkCache'],
                'fix' => [$this, 'fixCache'],
            ],
            'routes' => [
                'label' => 'Route Configuration',
                'check' => [$this, 'checkRoutes'],
                'fix' => [$this, 'fixRoutes'],
            ],
        ];

        $results = [];
        $checkCount = count($checks);
        $currentCheck = 1;

        foreach ($checks as $key => $checkConfig) {
            if ($key === 'database' && $this->option('skip-db')) {
                continue;
            }

            $this->showSpinner("Checking {$checkConfig['label']} ({$currentCheck}/{$checkCount})...");

            try {
                $result = call_user_func($checkConfig['check']);
                $result['label'] = $checkConfig['label'];
                $results[$key] = $result;

                if (!$result['status'] && $checkConfig['fix']) {
                    $this->fixableIssues[$key] = $checkConfig;
                }

            } catch (Exception $e) {
                $results[$key] = [
                    'status' => false,
                    'label' => $checkConfig['label'],
                    'message' => "Check failed: " . $e->getMessage(),
                    'details' => []
                ];
            }

            $this->hideSpinner();
            $currentCheck++;
        }

        return $results;
    }

    private function checkEnvironment()
    {
        $details = [];
        $envExists = File::exists(base_path('.env'));

        if (!$envExists) {
            $exampleExists = File::exists(base_path('.env.example'));
            return [
                'status' => false,
                'message' => 'File .env tidak ditemukan',
                'details' => [
                    'Suggestion' => $exampleExists ?
                        'Copy dari .env.example: cp .env.example .env' :
                        'Buat file .env manual'
                ]
            ];
        }

        // Cek environment variables penting
        $requiredVars = ['APP_KEY', 'DB_CONNECTION', 'DB_HOST', 'DB_DATABASE'];
        $missingVars = [];

        foreach ($requiredVars as $var) {
            if (empty(env($var))) {
                $missingVars[] = $var;
            }
        }

        if (!empty($missingVars)) {
            $details['Missing Variables'] = implode(', ', $missingVars);
        }

        return [
            'status' => empty($missingVars),
            'message' => empty($missingVars) ? 'Environment configuration OK' : 'Environment variables missing',
            'details' => $details
        ];
    }

    private function checkAppKey()
    {
        $key = config('app.key');
        $status = $key && strlen($key) > 0 && $key !== 'base64:';

        return [
            'status' => $status,
            'message' => $status ? 'Application key is set' : 'Application key is missing',
            'details' => $status ? [] : ['Run: php artisan key:generate']
        ];
    }

    private function checkDatabase()
    {
        try {
            DB::connection()->getPdo();

            // Coba ambil count tables (support berbagai database)
            try {
                if (config('database.default') === 'mysql') {
                    $tables = DB::select('SHOW TABLES');
                    $tableCount = count($tables);
                } else {
                    $tableCount = 'N/A';
                }
            } catch (Exception $e) {
                $tableCount = 'Unknown';
            }

            return [
                'status' => true,
                'message' => 'Database connection successful',
                'details' => [
                    'Tables count' => $tableCount,
                    'Connection' => config('database.default')
                ]
            ];
        } catch (Exception $e) {
            return [
                'status' => false,
                'message' => 'Database connection failed',
                'details' => [
                    'Error' => $e->getMessage(),
                    'Suggestion' => 'Periksa konfigurasi database di .env'
                ]
            ];
        }
    }

    private function checkStoragePermissions()
    {
        $paths = [
            storage_path(),
            storage_path('app'),
            storage_path('framework'),
            storage_path('logs'),
        ];

        $details = [];
        $allWritable = true;

        foreach ($paths as $path) {
            $isWritable = File::isDirectory($path) && is_writable($path);
            $details[basename($path)] = $isWritable ? 'Writable' : 'Not Writable';
            if (!$isWritable) {
                $allWritable = false;
            }
        }

        // Cek storage link
        $storageLink = public_path('storage');
        $hasStorageLink = File::exists($storageLink);
        $details['storage_link'] = $hasStorageLink ? 'Exists' : 'Missing';

        return [
            'status' => $allWritable,
            'message' => $allWritable ? 'Storage permissions OK' : 'Storage permission issues',
            'details' => $details
        ];
    }

    private function checkBootstrapCache()
    {
        $paths = [
            base_path('bootstrap/cache'),
        ];

        $details = [];
        $allWritable = true;

        foreach ($paths as $path) {
            if (!File::isDirectory($path)) {
                try {
                    File::makeDirectory($path, 0755, true);
                } catch (Exception $e) {
                    // Ignore creation error
                }
            }
            $isWritable = is_writable($path);
            $details[basename($path)] = $isWritable ? 'Writable' : 'Not Writable';
            if (!$isWritable) {
                $allWritable = false;
            }
        }

        return [
            'status' => $allWritable,
            'message' => $allWritable ? 'Bootstrap cache permissions OK' : 'Bootstrap cache permission issues',
            'details' => $details
        ];
    }

    private function checkComposer()
    {
        $autoloadExists = File::exists(base_path('vendor/autoload.php'));
        $composerLockExists = File::exists(base_path('composer.lock'));

        $details = [
            'Autoload' => $autoloadExists ? 'Exists' : 'Missing',
            'Composer.lock' => $composerLockExists ? 'Exists' : 'Missing'
        ];

        if ($autoloadExists) {
            try {
                $composerJson = json_decode(File::get(base_path('composer.json')), true);
                if (isset($composerJson['require']['php'])) {
                    $details['PHP Version Required'] = $composerJson['require']['php'];
                }
            } catch (Exception $e) {
                // Ignore error
            }
        }

        return [
            'status' => $autoloadExists,
            'message' => $autoloadExists ? 'Composer dependencies installed' : 'Composer dependencies missing',
            'details' => $details
        ];
    }

    private function checkNode()
    {
        $details = [];

        // Check Node.js
        try {
            $process = Process::fromShellCommandline('node -v');
            $process->run();
            $nodeVersion = $process->isSuccessful() ? trim($process->getOutput()) : 'Not found';
            $details['Node.js'] = $nodeVersion;
        } catch (Exception $e) {
            $details['Node.js'] = 'Not installed';
        }

        // Check NPM
        try {
            $process = Process::fromShellCommandline('npm -v');
            $process->run();
            $npmVersion = $process->isSuccessful() ? trim($process->getOutput()) : 'Not found';
            $details['NPM'] = $npmVersion;
        } catch (Exception $e) {
            $details['NPM'] = 'Not installed';
        }

        // Check node_modules
        $nodeModulesExists = File::exists(base_path('node_modules'));
        $details['node_modules'] = $nodeModulesExists ? 'Exists' : 'Missing';

        $status = $nodeModulesExists && $details['Node.js'] !== 'Not installed';

        return [
            'status' => $status,
            'message' => $status ? 'Node.js environment OK' : 'Node.js issues detected',
            'details' => $details
        ];
    }

    private function checkVite()
    {
        $viteConfigs = [
            base_path('vite.config.js'),
            base_path('vite.config.mjs'),
            base_path('vite.config.cjs'),
            base_path('vite.config.ts'),
        ];

        $configExists = false;
        foreach ($viteConfigs as $config) {
            if (File::exists($config)) {
                $configExists = true;
                break;
            }
        }

        $packageJsonExists = File::exists(base_path('package.json'));

        $details = [
            'Vite Config' => $configExists ? 'Exists' : 'Missing',
            'Package.json' => $packageJsonExists ? 'Exists' : 'Missing'
        ];

        if ($packageJsonExists) {
            try {
                $packageJson = json_decode(File::get(base_path('package.json')), true);
                if (isset($packageJson['devDependencies'])) {
                    $details['Dev Dependencies'] = implode(', ', array_keys($packageJson['devDependencies']));
                }
            } catch (Exception $e) {
                // Ignore error
            }
        }

        return [
            'status' => $configExists && $packageJsonExists,
            'message' => $configExists ? 'Vite configuration OK' : 'Vite configuration missing',
            'details' => $details
        ];
    }

    private function checkPhpVersion()
    {
        $currentVersion = PHP_VERSION;
        $requiredVersion = '8.1';
        $status = version_compare($currentVersion, $requiredVersion, '>=');

        $details = [
            'Current Version' => $currentVersion,
            'Required Version' => $requiredVersion,
            'Status' => $status ? 'OK' : 'Upgrade needed'
        ];

        return [
            'status' => $status,
            'message' => $status ? 'PHP version OK' : 'PHP version too old',
            'details' => $details
        ];
    }

    private function checkCache()
    {
        try {
            // Simple cache check - try to put and get a value
            cache()->put('doctor_test', 'ok', 1);
            $value = cache()->get('doctor_test');
            cache()->forget('doctor_test');

            $status = $value === 'ok';

            return [
                'status' => $status,
                'message' => $status ? 'Cache configuration OK' : 'Cache not working',
                'details' => []
            ];
        } catch (Exception $e) {
            return [
                'status' => false,
                'message' => 'Cache configuration issue',
                'details' => ['Error' => $e->getMessage()]
            ];
        }
    }

    private function checkRoutes()
    {
        try {
            Artisan::call('route:list', ['--columns' => 'uri']);
            $output = Artisan::output();
            $lines = array_filter(explode("\n", $output));
            $routeCount = count($lines) - 4; // Adjust for header/footer

            return [
                'status' => $routeCount > 0,
                'message' => 'Routes configuration OK',
                'details' => [
                    'Routes Count' => max(0, $routeCount)
                ]
            ];
        } catch (Exception $e) {
            return [
                'status' => false,
                'message' => 'Routes configuration issue',
                'details' => ['Error' => $e->getMessage()]
            ];
        }
    }

    private function showResults($results)
    {
        $this->newLine();
        $this->line("<fg=blue>┌──────────────────────────────────────────────────────────────┐</>");
        $this->line("<fg=blue>│</> <fg=white;options=bold>📋 DIAGNOSTIC RESULTS</>" . str_repeat(' ', 40) . "<fg=blue>│</>");
        $this->line("<fg=blue>├──────────────────────────────────────────────────────────────┤</>");

        $healthyCount = 0;
        $issueCount = 0;

        foreach ($results as $result) {
            if ($result['status']) {
                $healthyCount++;
            } else {
                $issueCount++;
            }

            $icon = $result['status'] ? '✅' : '❌';
            $color = $result['status'] ? 'green' : 'red';

            $label = $result['label'] ?? 'Unknown';
            $padding = 50 - min(50, strlen($label));

            $this->line("<fg=blue>│</> {$icon} <fg={$color}>{$label}</>" . str_repeat(' ', $padding) . "<fg=blue>│</>");

            // Tampilkan detail untuk semua hasil yang gagal
            if (!$result['status']) {
                $message = $result['message'] ?? 'No message';
                $msgPadding = 48 - min(48, strlen($message));
                $this->line("<fg=blue>│</>   <fg=gray>{$message}</>" . str_repeat(' ', $msgPadding) . "<fg=blue>│</>");

                if (!empty($result['details'])) {
                    foreach ($result['details'] as $detailKey => $detailValue) {
                        $detailLine = "    <fg=yellow>{$detailKey}:</> <fg=white>{$detailValue}</>";
                        $detailPadding = 50 - min(50, strlen(strip_tags($detailLine)));
                        $this->line("<fg=blue>│</>{$detailLine}" . str_repeat(' ', $detailPadding) . "<fg=blue>│</>");
                    }
                    $this->line("<fg=blue>│</>" . str_repeat(' ', 58) . "<fg=blue>│</>");
                }
            }
        }

        $this->line("<fg=blue>├──────────────────────────────────────────────────────────────┤</>");
        $summaryLine = "<fg=white>Summary:</> <fg=green>{$healthyCount} healthy</fg> <fg=red>{$issueCount} issues</fg>";
        $summaryPadding = 58 - strlen(strip_tags($summaryLine));
        $this->line("<fg=blue>│</> {$summaryLine}" . str_repeat(' ', $summaryPadding) . "<fg=blue>│</>");

        // Tampilkan saran jika ada issues
        if ($issueCount > 0) {
            $this->line("<fg=blue>├──────────────────────────────────────────────────────────────┤</>");
            $this->line("<fg=blue>│</> <fg=yellow>💡 Suggestion: php artisan project:doctor --fix</>" . str_repeat(' ', 15) . "<fg=blue>│</>");
        }

        $this->line("<fg=blue>└──────────────────────────────────────────────────────────────┘</>");
    }

    private function autoFixIssues()
    {
        if (empty($this->fixableIssues)) {
            $this->line("\n<fg=green>🎉 Tidak ada masalah yang perlu diperbaiki!</>");
            return;
        }

        $this->newLine();
        $this->line("<fg=yellow>🛠️  MEMULAI PERBAIKAN OTOMATIS...</>");

        $fixedCount = 0;
        $failedCount = 0;

        foreach ($this->fixableIssues as $key => $checkConfig) {
            $this->showSpinner("Memperbaiki {$checkConfig['label']}...");

            try {
                call_user_func($checkConfig['fix']);
                $this->hideSpinner();
                $this->line("<fg=green>✅</> <fg=cyan>{$checkConfig['label']}:</> <fg=white>Fixed</>");
                $fixedCount++;
            } catch (Exception $e) {
                $this->hideSpinner();
                $this->line("<fg=red>❌</> <fg=cyan>{$checkConfig['label']}:</> <fg=white>Fix failed - {$e->getMessage()}</>");
                $failedCount++;
            }
        }

        $this->newLine();
        if ($fixedCount > 0) {
            $this->line("<fg=green>🎉 Berhasil memperbaiki {$fixedCount} masalah!</>");
        }
        if ($failedCount > 0) {
            $this->line("<fg=yellow>⚠️  {$failedCount} masalah perlu diperbaiki manual</>");
        }
    }

    // Fix methods
    private function fixEnvironment()
    {
        if (!File::exists(base_path('.env')) && File::exists(base_path('.env.example'))) {
            File::copy(base_path('.env.example'), base_path('.env'));
            $this->line("  <fg=gray>Created .env file from .env.example</>");
        }
    }

    private function fixAppKey()
    {
        Artisan::call('key:generate', ['--force' => true]);
    }

    private function fixStoragePermissions()
    {
        $paths = [storage_path(), base_path('bootstrap/cache')];
        foreach ($paths as $path) {
            if (File::isDirectory($path)) {
                @chmod($path, 0755);
            }
        }

        // Create storage link if missing
        if (!File::exists(public_path('storage'))) {
            Artisan::call('storage:link');
        }
    }

    private function fixBootstrapCache()
    {
        $path = base_path('bootstrap/cache');
        if (!File::isDirectory($path)) {
            File::makeDirectory($path, 0755, true);
        }
        @chmod($path, 0755);
    }

    private function fixComposer()
    {
        $this->line("  <fg=gray>Run: composer install</>");
    }

    private function fixNode()
    {
        $this->line("  <fg=gray>Run: npm install</>");
    }

    private function fixVite()
    {
        $viteConfig = base_path('vite.config.js');
        if (!File::exists($viteConfig)) {
            $basicConfig = <<<'JS'
import { defineConfig } from 'vite';
import laravel from 'laravel-vite-plugin';

export default defineConfig({
    plugins: [
        laravel({
            input: ['resources/css/app.css', 'resources/js/app.js'],
            refresh: true,
        }),
    ],
});
JS;
            File::put($viteConfig, $basicConfig);
            $this->line("  <fg=gray>Created basic vite.config.js</>");
        }
    }

    private function fixCache()
    {
        Artisan::call('cache:clear');
        Artisan::call('config:clear');
        Artisan::call('view:clear');
    }

    private function fixRoutes()
    {
        Artisan::call('route:clear');
    }

    private function fixDatabase()
    {
        $this->line("  <fg=gray>Check database configuration in .env file</>");
    }

    private function generateExitCode()
    {
        return !empty($this->fixableIssues) ? 1 : 0;
    }

    private function showSpinner($message)
    {
        $spinner = $this->spinnerChars[$this->spinnerIndex];
        $this->spinnerIndex = ($this->spinnerIndex + 1) % count($this->spinnerChars);

        $this->output->write("\r<fg=yellow>{$spinner}</> <fg=cyan>{$message}</>");
    }

    private function hideSpinner()
    {
        $this->output->write("\r\033[K");
    }
}
```

##### Cara menggunakan:
| Command | Deskripsi |
|----------|------------|
| `php artisan project:doctor` | Cek kesehatan project |
| `php artisan project:doctor --fix` | Cek & auto-fix masalah |
| `php artisan project:doctor --verbose` | Tampilkan hasil detail |
| `php artisan project:doctor --skip-db` | Lewati pemeriksaan database |

---

🧠 **Catatan:** Semua command ini dirancang untuk workflow yang efisien dan modular, agar pengembangan tetap cepat tanpa kehilangan stabilitas.