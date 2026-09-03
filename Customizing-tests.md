The following sections explain how you can use the DiskSpd parameters to customize tests so that they more closely emulate the performance factors that your environment requires. For threading, queuing, and CPU affinity see [Threading and concurrency](Threading-and-concurrency). For XML profile configuration see [XML profiles](XML-profiles).

## Set a test duration
The default measured test duration is 10 seconds. This can be changed with the `-d` parameter, for example `-d50` will result in a ~50 second long test. The actual measured test duration may be slightly longer than the requested time because of additional thread synchronization and precision of the operating system's sleep methods. The actual duration of the test is reported as part of the results.

A warm up time may also be specified, during which the specified I/O requests are being issued but no measurements are performed. The default warm up duration is 5 seconds and can be changed using the `-W` parameter (for example, `-W10` sets a 10-second warm up).

A cool-down period can be specified using the `-C` parameter; for example, `-C5` adds a 5 second cool-down period. The default cool-down time is 0 seconds. A use case for cool-down is to ensure that, especially in multi-system tests, all instances of DiskSpd are active during each instance's measurement period. Specify a cool-down which is at least as long as the time taken to launch the DiskSpd instances on the systems providing the test.

## Control caching
To control software (operating system) and hardware caching, use the `-S` parameter. The following caching modifiers can be applied:
* `<none>`: `-S` in isolation is equivalent to `-Su` (see below)
* `b`: enables software caching; this is the default
* `h`: disables software caching and sets write-through I/O
* `u`: disables software caching
* `r`: disables local caching (relevant to remote file systems only)
* `w`: enables write-through I/O

The default of buffered I/O is equivalent to stating `-Sb` explicitly.

Disabling the software cache introduces additional constraints:
* File access must begin at byte offsets within the file that are integer multiples of the volume's sector size.
* File access must be for numbers of bytes that are integer multiples of the volume's sector size. For example, if the sector size is 512 bytes, an application can request reads and writes of 512, 1024, or 2048 bytes, but not of 335, 981, or 7171 bytes.

The `-S` or `-Su` parameter is equivalent to using the FILE_FLAG_NO_BUFFERING flag with the Windows [CreateFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea) function.

The `-Sh` parameter disables both software caching and hardware write-caching and has the same constraints that apply to disabling software caching. It is equivalent to using both the FILE_FLAG_NO_BUFFERING and FILE_FLAG_WRITE_THROUGH flags with the Windows CreateFile function. The combination of `-Suw` is equivalent.

Write-through may be independently specified with `-Sw`. Stated in isolation, this the same as explicitly using `-Sbw` for cached write-through.

SATA HDDs will generally not honor write through intent on individual I/Os. Devices with persistent write caches – certain enterprise flash drives and most storage arrays – will complete write-through writes when the write is stable in cache. In both cases, `-S`/`-Su` and `-Sh`/`-Suw` will see equivalent behavior. In general and barring bugs, when write-through affects write I/O performance it indicates that normal writes are not in stable caches and data may be lost during hardware or power-down events.

The `-Sr` parameter is specific to running tests over remote file systems such as SMB and disables the local cache while leaving the remote system's cache enabled. This can be useful when investigating the remote file system's wire transport performance and behavior, allowing a wire-limited read test to occur without needing extremely fast storage subsystems. This can be combined with `w` (`-Srw`) to specify write-through on the server.

### Use BypassIO

BypassIO can bypass file-system, volume, and storage-stack filters. It requires Windows 11 or later and NTFS. It supports read operations with unbuffered I/O (`-Su`); it cannot be combined with writes or memory-mapped I/O.

* `-Sy` allows the test to continue when file-system filters are bypassed but volume or storage filters prevent full bypass.
* `-SY` requires full bypass and fails the test when either stack cannot be bypassed.

DiskSpd reports the driver that prevents bypass when that information is available.

## Set random or sequential access hints
The `–f<rst>` parameters result in the random-access, sequential-only and/or temporary file hints being indicated to the operating system when opening the targets.

These hints are generally applicable only to files and only if software caching is enabled for the test. They are equivalent to using the following flags with the Windows CreateFile function:
* `r`: FILE_FLAG_RANDOM_ACCESS
* `s`: FILE_FLAG_SEQUENTIAL_SCAN
* `t`: FILE_ATTRIBUTE_TEMPORARY

Please see the operating system documentation for the [CreateFile](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea) function for the behavioral definitions of these options. Note that the random access and sequential-only hints indicate access patterns which are exclusive of the other and combining them may result in unusual behavior.

The temporary file attribute only takes effect if the file is newly created (see [Create test files automatically](Customizing-tests#create-test-files-automatically)) and has the effect of delaying background cache writes until memory pressure requires progress or the file is closed. In conventional use, this allows a spill file to be created on the assumption that it will be quickly deleted, avoiding all writes. This may be useful in focused performance tests for similar reasons.

## Block Size
The block size used for I/O operations is set with the `-b` parameter. The default value is 64KiB.

## Test random I/O
The `-r` parameter turns on random I/O access. The file offset at which the I/O operation will be performed is chosen randomly before each I/O operation. All offsets are aligned to the size specified with the `-r` parameter.

If you use the `-r` parameter without specifying the size, offsets are block-aligned. The block size is set with the `-b` parameter.

This parameter can't be used with the `-s` parameter, because `-s` defines the offset for the next I/O operation and in case of random I/O the offset of the next operation is not a constant value. If both `-r` and `-s` are specified, `-r` overrides `-s`.

## Test sequential I/O
The `-s` sequential I/O parameter specifies the stride from the prior I/O to the next operation. For example, if a 64KiB stride is chosen for a 4KiB block size, the first I/O will be at zero, the second at 64KiB and so forth.

After the whole file is read, I/O resumes at the base offset (`-B`) or zero, as appropriate.

If multiple threads operate on a single target, the threads will operate independently and the target will see multiple sequential streams. This is most useful with thread stride (`-T`, see [Thread stride](Threading-and-concurrency#thread-stride)).

If the optional interlocked (`i`) qualifier is used, `-si`, a single interlocked offset is shared between all threads operating on a given target. This mode is most useful when a single sequential pattern is desired and a single thread is unable to fully drive very fast storage. Interlocked operations may introduce overhead. Note that `-si` conflicts with `-p`, `-rs`, and `-T`.

## Perform a write test
Use the `-w` parameter to specify the mix of I/O operations, as a percentage of write requests to issue in increments of 1%. The default is 0% write, or 100% read.

The following are equivalent and result in a 100% read-only workload: omitting `-w`, specifying `-w` with no percentage and `-w0`.

As example of a mixed load `-w10` will result in a 10% write workload, with the remaining 90% being reads. This is implemented as a random choice at the dispatch of each operation. DiskSpd does not track the resulting mix and instead relies on the long-term behavior of the random number generator to deliver the expected ratio.

**CAUTION**: A write test will destroy existing data without issuing a warning.

## Set target bounds: base offset and length

Use the `-B` parameter to specify the range of the target to issue I/O to. The parameter states a base offset and an optional length: `-B<base>[:length]`. No I/O will be peformed between the start of the target and the base offset. I/O will be issued up to the last addressable offset of the target If `length` is not specified.

By default, I/O is issued across the entire target.

* random operations (`-r`) are issued at base + \<random offset>
* sequential operations (`-s`) wrap back to the base offset

For example, the following command runs a 10 second test on physical drive 1 with a block size of 8KiB and skips the first 10 blocks (80KiB):

> `diskspd -b8K -B10b #1`

When both base and length are specified, only the range `[base, base+length)` is tested.

> `diskspd -b4K -B1G:2G -r #1`

This tests random 4KiB I/O to the 2GiB range starting at offset 1GiB.

The `-f` parameter can also be used to specify a maximum target offset; `-Bbase -f(base+length)` is the same as `-Bbase:length`. This tests the same range as the previous example:

> `diskspd -b4k -B1G -f3G -r #1`

## Limit the total number of threads

See [Thread models](Threading-and-concurrency#thread-models-per-target-threads-vs-fixed-threads) in the Threading and concurrency page.

## Access from multiple threads & thread stride

See [Thread stride](Threading-and-concurrency#thread-stride) in the Threading and concurrency page.

## Number of outstanding I/O requests

See [Number of outstanding I/O requests](Threading-and-concurrency#number-of-outstanding-io-requests) in the Threading and concurrency page.

## Balance queues

See [Thread Operation](Threading-and-concurrency#thread-operation) in the Threading and concurrency page.

## Alternatively, specify "think" time and I/O bursts

See [Think time and I/O bursts](Threading-and-concurrency#think-time-and-io-bursts) in the Threading and concurrency page.

## Rate limits

See [Rate limits](Threading-and-concurrency#rate-limits) in the Threading and concurrency page.

## Use completion routines instead of I/O completion ports

See [Completion routines](Threading-and-concurrency#completion-routines) in the Threading and concurrency page.

## Set CPU affinity

See [CPU affinity](Threading-and-concurrency#cpu-affinity) in the Threading and concurrency page.

## Create test files automatically
Use the `-c` parameter to indicate that the target files to be used in testing should be created (or recreated) with the specified size. There is no default size.

For example, the following command creates two 100 MiB files, c:\test1 and d:\test2 and runs a 20 second read test on both files:

> `diskspd -c100M -d20 c:\test1 d:\test2`

When creating files, DiskSpd ensures that the valid data length as tracked by the file system is the same as the size of the file prior to starting test operations. If possible, an optimized fast path is taken using the Windows [SetFileValidData](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-setfilevaliddata) function. However, if the test is run in a security context which does not have access to the SeManageVolumePrivilege privilege that the function requires, the file must be written through once prior to test operations which may take significant time for large files. See the Windows SetFileValidData function reference for more information. Administrative contexts generally have access to this privilege.

DiskSpd will display a warning if the slow path is taken:
```
WARNING: Could not set privileges for setting valid file size; will use a slower method of preparing the file
```

IMPORTANT: The optimized fast path for extending valid data length may expose previously written but logically deleted content from the storage subsystem. Ensure that if this path is used, either:

* test files are not accessible by unauthorized users
* the storage subsystem provides protection for previously deleted data

## Separate buffers for read and write operations
Each thread allocates a separate buffer for read I/O operations and write I/O operations. The reason for having one buffer per thread instead of having one buffer for all of the threads is to speed up processing in NUMA systems. Threads should use memory from the node on which they are running because that is faster than accessing memory from a different node. Separate buffers should also increase the chances of cache locality.

The `-bs` option controls separation between thread I/O buffers. `-bsp` (default) separates buffers so that their page-table entries do not share a processor-cache line. `-bsn` uses the system-default allocation layout. The effective separation is recorded in result output. Large pages (`-l`) take priority over buffer separation.

## Specifying write entropy
Separate buffers are used for reads and writes so that read operations won't overwrite the write buffer contents.  The write buffer is initialized with a repeating byte pattern of 0x00, 0x01, 0x02, … 0xFF, 0x00, 0x01, 0x02 and so forth. The `-Z` parameter instead causes these buffers to be zeroed at the start of the test.

In many modern storage systems, data is compressed and/or de-duplicated in-line or near-line to the I/O path. The extent to which data can be compressed or de-duplicated can have strong effects on storage performance. Therefore, some control on the entropy (randomness) of data is useful to both test whether a storage system is performing such actions, in comparing performance with highly compressible and incompressible data, or in choosing a data pattern which may be appropriate for a given workload simulation such as a sample database.

The `-Zr` option causes the write buffer to be filled with random content immediately before issuing an I/O. This has a run-time cost but provides the most randomness in the data written (no duplicate blocks of bytes).

The `-Z<size>[K|M|G|b]` option instead causes dedicated per-target write source buffers of the specified size to be allocated. Write content is selected from these buffers at random on a 4-byte alignment. This allows for many distinct block-sized patterns to be chosen from a small source buffer. For instance, an 8KiB write source buffer used for a 4KiB block test provides (8KiB - 4KiB) / 4 = 1024 potentially unique blocks.

By default, write source buffers will be filled with random data. With the `-Z<size>[K|M|G|b],<file>` option, a sample file can be provided whose initial contents (from byte zero) is used initialize the write source buffers. If the file is smaller than the desired buffer size, its content is repeated into the buffer until they are filled. Each write source buffer filled with random data will be distinct, but each filled from a sample file will have the same content.

The options here are useful when testing different scenarios:
1. If the storage stack doesn't support compression/dedup: Don't specify `-Z` at all.
2. If the storage stack supports compression:
   * If you don't want the data to be compressible: Use `-Z<size>`.
   * If you want the data to be partially compressible: Use `-Z<size>,<file>` with a source file that contains appropriately compressible content.
   * If you want the data to be fully compressible: Use `-Z`.
3. If the storage stack supports dedup:
   * If you don't want the content to be dedupable: Use `-Zr`.
   * If you want the content to be partially dedupable: Use `-Z<size>` where size is chosen such that 512 / (\<size> - I/O size) * 100 is the percent of content that should be duplicated.
   * If you want the content to be fully dedupable: Use `-Z`.

## Support for large pages
In certain cases, it may be useful to use large-page support for I/O buffers. This is specified using the `-l` parameter, which requires the user to have access to the SeLockMemoryPrivilege privilege.

By default, DiskSpd allocates buffers as follows:
```
VirtualAlloc(…, MEM_COMMIT, PAGE_READWRITE)
```

The `-l` parameter instead does:
```
VirtualAlloc(…, MEM_COMMIT | MEM_RESERVE | MEM_LARGE_PAGES, PAGE_EXECUTE_READWRITE)
```

## Including Event Tracing for Windows (ETW) statistics
DiskSpd can display data concerning events from an NT Kernel Logger trace session. Because event tracing carries additional overhead, it's turned off by default. You can use the following parameters to turn on event tracing for one or more groups of kernel events:
* `-eDISK_IO`:  Trace physical disk I/O events.
* `-ePROCESS`:  Trace process start and end events.
* `-eTHREAD`:  Trace thread start and thread end events.
* `-eIMAGE_LOAD`:  Trace image loads.
* `-eMEMORY_PAGE_FAULTS`:  Trace all memory page faults.
* `-eMEMORY_HARD_FAULTS`:  Trace only hard page faults.
* `-eNETWORK`:  Trace TCP/IP and UDP/IP send and receive events.
* `-eREGISTRY`:  Trace registry calls.

By default, DiskSpd instructs the NT Kernel Logger to use non-paged memory for event tracing. If you want the NT Kernel Logger to use paged memory, include the `-ep` parameter.

Furthermore, ETW data will be time stamped using the high-resolution Query Performance Counter timer. This can be adjusted as follows:
* `-eq`: Query Performance Counter [default]
* `-ec`: CPU cycle counter
* `-es`: System time

The following command instructs DiskSpd to display trace data for physical disk I/O events and registry events:

> `diskspd -eDISK_IO -eREGISTRY testfile.dat`

The test will return data similar to the following:
```
ETW:
----

        Disk I/O
                Read: 128
                Write: 28
        Registry
                NtCreateKey: 1
                NtDeleteKey: 0
                NtDeleteValueKey: 0
                NtEnumerateKey: 0
                NtEnumerateValueKey: 0
                NtFlushKey: 0
                NtOpenKey: 222
                NtQueryKey: 118
                NtQueryMultipleValueKey: 0
                NtQueryValueKey: 229
                NtSetInformationKey: 0
                NtSetValueKey: 0


          ETW Buffer Settings & Statistics
--------------------------------------------------------
(KB)                           Buffers   (Secs)   (Mins)
Size  | Min |  Max  |  Free  | Written  | Flush    Age
138       4     26     7        225         0       15

Allocated Buffers:      7
Lost Events:            0
Lost Log Buffers:       0
Lost Real Time Buffers: 203
```

## Display a progress indicator
A progress indicator can be helpful, especially for long-running tests and debugging purposes. By default, no progress indicator is displayed as it can affect performance. If you want to see one, use the `-P` parameter to specify the number of completed I/O operations after which DiskSpd will print a dot as a progress indicator. For example, `-P10000` adds a dot after every 10,000 completed I/O operations. The number of completed I/O operations is calculated independently by each thread.

## Control the initial state of the random number generator
Use the `-z[seed]` parameter to control the initial state of the random number generator. By default, a seed value of zero is used. If the parameter is specified without an explicit seed the value of the Windows [GetTickCount](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-gettickcount) function is used, which is a high-resolution counter based on the current system uptime.

Note that the total behavior of a multi-threaded test also depends on thread scheduling effects, so the random number generator is not a complete control on test behavior.

## Run DiskSpd in verbose mode
Use the `-v` parameter to run DiskSpd in verbose mode. In verbose mode, DiskSpd returns the following information about its actions:
* When a worker thread is created
* When start and end signals are sent to worker threads
* Start and stop time for each NT Kernel Logger session
* Actual warmup, measured, and cooldown intervals versus expected

The `-vs` variant provides additional summary statistics without full verbose output.

Note: Displaying detailed I/O information has been migrated to an Event Tracing for Windows event to minimize the performance impact.

## Capturing Event Tracing for Windows (ETW) events from DiskSpd
DiskSpd provides Event Tracing for Windows (ETW) events. When tracing is enabled, DiskSpd provides the following information about its actions:
* When a warm-up, run-time or cool-down phase starts or stops
* The offset of the next I/O operation (along with the worker thread number, the I/O type and block size)
* A set of statistics that include the number of bytes and I/O count issued during the run phase

To capture the run-time and statistics events, the [Windows Performance Recorder (WPR)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-recorder) can be used with the [diskspd.wprp](https://github.com/Microsoft/diskspd/blob/master/diskspd.wprp) profile:

> `wpr -start diskspd.wprp!DiskSpd.Light`

After running DiskSpd the trace can be stopped using the following command:

> `wpr -stop diskspd.etl`

If more detailed information is required, WPR can be configured to capture verbose tracing:

> `wpr -start diskspd.wprp!DiskSpd.Verbose`

The ETL trace can then be analyzed using tools such as the [Windows Performance Analyzer (WPA)](https://learn.microsoft.com/en-us/windows-hardware/test/wpt/windows-performance-analyzer).

## Use named events to synchronize testing
DiskSpd can synchronize on named events that the user provides. If any event that is specified using these parameters (`-ys`, `-yf`, `-yr`, or `-yp`) does not exist, DiskSpd creates a notification event.
* If the `-yr` parameter is specified (for example, `-yrMyStartEvent`), DiskSpd initializes itself but does not start the test (not even the warm up phase) until the specified event is set.
* Similarly, you can specify a custom stop event with the `-yp` parameter (for example, `-ypMyStopEvent`). By default, a test run ends when the specified test time elapses or the user presses Ctrl+C to cancel the test. With the `-yr` parameter, the test run ends and results are displayed, when the stop event occurs. Moreover, if the stop event is provided, Ctrl+C becomes associated with the stop event, enabling you to stop all DiskSpd instances waiting on the same object at the same time by pressing CTRL+C in one of them.
* The events can be set by any external tool or by running DiskSpd with the parameter `-ye` (for example, `-yeMyStartEvent`). You can specify multiple instances of the `-ye` parameter if needed.
* There are also two more events that, if provided by the user, send a notification when the actual test begins and ends. An event provided with `-ys` (for example, `-ysMyTestStartedEvent`) is signaled right before the measurements start; an event provided with `-yf` (for example, `-yfMyTestFinishedEvent`) sends a notification right after measurements are completed.

## Use an XML file to provide DiskSpd parameters

See [XML profiles](XML-profiles) for detailed documentation on using XML profiles, including template target paths, overriding profile defaults, and creating profiles with `-Rp`.

## Creating an XML profile file

See [Creating an XML profile with -Rp](XML-profiles#creating-an-xml-profile-with--rp) in the XML profiles page.

## Specify multiple time spans in the XML profile

See [When to use XML profiles](XML-profiles#when-to-use-xml-profiles) in the XML profiles page.

## Canceling a test run
You can cancel a DiskSpd run at time by pressing CTRL+C. DiskSpd exits gracefully and displays all of the data it collected before the cancellation as long as the warm-up period has completed.
