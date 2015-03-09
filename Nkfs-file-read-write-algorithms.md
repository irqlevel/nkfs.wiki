### FID, BID, PID's:
Each file has unique id - FID.

Each file has blocks with unique ids BID’s.

Each file block converted through (n, k) scheme into parts - PID’s.

Block size = 1MB.

PID = [127..28][27..8][7..0] - 100 bit random (unique) , 20 bit - (block number), 8bit - (n,k) part number.

So, max file size is = 2^20 * 1MB =1TB.

BID = [127..28][27..8][7..0=0].

FID = [127..28][27..8=0x0][7..0=0] = BID0x0.

Each part has meta info:
PID, size, n, k, create time, write time, access time, ref counter.

### Read block algorithm (params: FID, LBN - logical block number):
1. Construct BID by FID and LBN. BID = FID[127..28][27..8=LBN][7..0=0].
2. Construct PID’s : PID’s = {BID|1}...{BID|n+1}.
3. Search at least k PID’s with latest write time, update PID’s access time.
4. Convert at least k PID’s into block content by (n,k) scheme.

### Write block algorithm (params: FID, LBN, data):
1. Construct BID by FID and LBN. BID = FID[127..28][27..8=LBN][7..0=0].
2. Construct PID’s : PID’s = {BID|1...BID|n+1}. Convert data into PID’s.
3. Register and place PID’s.

### Garbage collector:
1. Search parts with obsolete write time and delete them.

### Query file size algorithm:
1. Binary search of file size by possible BID’s.
