検索中に　timeout　が発生するために、

1)timeout は、laravel のprocess管理で発生しており、 vendor/symfony/process/Process.php 
#L1610
     public function __construct(array $command, ?string $cwd = null, ?array $env = null, mixed $input = null, ?float $timeout = 2400) 

The process has been signaled with signal "9". 
<-- memory error : too much ???? 