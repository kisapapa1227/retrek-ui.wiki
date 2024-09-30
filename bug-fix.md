1)timeout は、laravel のprocess管理で発生しており、<br>
 vendor/symfony/process/Process.php 
#L1610<br>
     public function __construct(array $command, ?string $cwd = null, ?array $env = null, mixed $input = null, ?float $timeout = 2400) <br>
$timeout を 60 から適当な秒数に変更<br>
<--- laravel の規定値を変更するために、hand edit が必要になる <-- 汎用的でないので
RetrekController.phpで73行目：ここのプロセスで設定可能
        $process->setTimeout(0); # 有限値でも良いが、これで制限なしだと思われる
        $process->run();


<br>
2) The process has been signaled with signal "9". <br>
Expansion を大きくすると発生(500)。メモリー使い切りで、プロセス kill の可能性が高いが要観察。
(09202024)