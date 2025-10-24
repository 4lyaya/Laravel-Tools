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

| Command | Deskripsi |
|----------|------------|
| `php artisan project:serve` | Jalankan server development (dengan animasi) |
| `php artisan project:serve --port=3000` | Jalankan di port custom |
| `php artisan project:serve --no-npm` | Jalankan tanpa proses NPM |
| `php artisan project:serve --simple` | Jalankan dalam mode sederhana |

---

## PROJECT SETUP
| Command | Deskripsi |
|----------|------------|
| `php artisan project:setup` | Setup project lengkap dengan animasi |
| `php artisan project:setup --simple` | Setup dalam mode sederhana |
| `php artisan project:setup --no-npm --fresh` | Setup tanpa NPM dan reset database |
| `php artisan project:setup --no-npm` | Setup hanya composer + migrasi database |

---

# 👥 USER MANAGEMENT COMMANDS

## USER CREATE
| Command | Deskripsi |
|----------|------------|
| `php artisan user:create` | Mode interaktif normal |
| `php artisan user:create --quick --name="John Doe" --role=admin` | Mode cepat (non-interaktif) |
| `php artisan user:create --name="Budi Santoso"` | Buat user dengan nama spesifik |

---

## USER DELETE
| Command | Deskripsi |
|----------|------------|
| `php artisan user:delete --role=admin` | Hapus user berdasarkan role |
| `php artisan user:delete --search="john"` | Hapus berdasarkan hasil pencarian |
| `php artisan user:delete --id=123 --force` | Hapus langsung berdasarkan ID |
| `php artisan user:delete --limit=100 --role=guru` | Custom limit dan filter role |

---

## USER INSPECT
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
| Command | Deskripsi |
|----------|------------|
| `php artisan make:module {name} --level=basic` | Buat modul dasar |
| `php artisan make:module {name} --level=advanced` | Buat modul tingkat lanjut |
| `php artisan make:module {name} --level=premium` | Buat modul lengkap dengan fitur premium |

---

## DELETE MODULE
| Command | Deskripsi |
|----------|------------|
| `php artisan delete:module Product --dry-run` | Simulasi penghapusan (tanpa eksekusi) |
| `php artisan delete:module Product --keep-migration` | Hapus modul tapi simpan migrasi |
| `php artisan delete:module Product --force` | Force delete tanpa konfirmasi |
| `php artisan delete:module Product` | Hapus modul dengan konfirmasi |
| `php artisan delete:module Product --force --keep-migration` | Hapus tanpa konfirmasi & simpan migrasi |

---

# 🩺 DOCTOR CHECK-UP

| Command | Deskripsi |
|----------|------------|
| `php artisan project:doctor` | Cek kesehatan project |
| `php artisan project:doctor --fix` | Cek & auto-fix masalah |
| `php artisan project:doctor --verbose` | Tampilkan hasil detail |
| `php artisan project:doctor --skip-db` | Lewati pemeriksaan database |

---

🧠 **Catatan:** Semua command ini dirancang untuk workflow yang efisien dan modular, agar pengembangan tetap cepat tanpa kehilangan stabilitas.