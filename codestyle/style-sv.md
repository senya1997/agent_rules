# Рекомендации по код-стайлу HDL и FPGA

Для любых новых наработок использовать строго SystemVerilog минимум версии стандарта 2017 года включительно или выше.

За основу для codestyle взять https://github.com/chipsalliance/verible, а именно [`verible-verilog-lint`](https://github.com/chipsalliance/verible/blob/master/verible/verilog/tools/lint) и [`verible-verilog-format`](https://github.com/chipsalliance/verible/blob/master/verible/verilog/tools/formatter). 

Команды ниже выполняются из корня workspace. Вместо `example.sv` укажите путь к своему файлу.

### verible-verilog-lint

Список всех правил доступен по ссылке (вся эта информация есть на странице утилиты) https://chipsalliance.github.io/verible/verilog_lint.html.

Дополнительные правила линтера заданы в файле [`.rules.verible_lint`](./.rules.verible_lint).

Используйте суффикс `_if` и для имени типа интерфейса (`interface axi4s_if;`), и для имени интерфейсного порта (`s_data_if`).
Для `modport` используйте суффикс `_mp`, например `slv_mp` или `mst_mp`.
Правило `interface-name-style` проверяет имя типа. Правило `port-name-suffix` требует суффикс направления,
хотя один интерфейс может объединять сигналы разных направлений.
Поэтому [`.waivers.verible_lint`](./.waivers.verible_lint) исключает из проверки направления только строки
с одним интерфейсным портом вида `axi4s_if.slv_mp s_data_if` или `axi4s_if s_data_if`.

```bash
verible-verilog-lint \
    --rules_config=agent_rules/codestyle/.rules.verible_lint \
    --waiver_files=agent_rules/codestyle/.waivers.verible_lint \
    example.sv
```

### verible-verilog-format

Параметры форматтера заданы в файле [`.verible-format.flags`](./.verible-format.flags).

```bash
verible-verilog-format --flagfile=agent_rules/codestyle/.verible-format.flags example.sv
```

Допускается отключать форматтер для определенных участков кода, если его применение негативно влияет на читаемость (только в **исключительных** случаях):

```
// verilog_format: off
... untouched code ...
// verilog_format: on
```

### Комментарии

- Комментарии пишем только на русском.
- Сообщения об ошибках пишем только на русском.
- Комментировать каждую строчку - излишне. Лучше придерживаться принципа Self-documented кода.

### Наименование переменных и модулей

- Использовать говорящие имена для всех сущностей.
  - Не экономить буквы просто так (не `D_W`/`DATA_WD`/`DWDT`/`DATA_WDTH`, а `DATA_WIDTH`).
- При создании экземпляров модулей/ip использовать префикс `i_`.

  - Названия инстансов должны быть говорящими, а не просто дублировать название модуля:

    Если нужны два экземпляра p_ip_axi4s_data_fifo, то это не должны быть инстансы i0_p_ip_axi4s_data_fifo, i2_p_ip_axi4s_data_fifo. Ожидаются говорящие названия вроде i_input_buffer, i_output_buffer.

- Все package должны иметь суффикс `_pkg`.


- Если модуль имеет два идентичных по назначению интерфейса, но с разными направлениями, то префиксом `s_` обозначается slave, т.е. приёмная сторона, префиксом `m_` обозначается master, т.е. передающая часть:

  ```verilog
  module axi4s_reg_connect (
      axi4s_if.slv_mp s_data_if,
      axi4s_if.mst_mp m_data_if
  );
  ```

  ```verilog
  module spectrum (
      input  s_tdata_i,
      input  s_tvalid_i,
      output s_tready_o,
      output m_tdata_o,
      output m_tvalid_o,
      input  m_tready_i
  );
  ```

- Для задержанных на один или несколько тактов сигналов использовать суффикс `_d` или `_dN` для задержанного на **N** тактов сигнала.

  ```verilog
  logic write_en_d1, write_en_d2;
  
  always_ff @(posedge clk_i) begin 
      write_en_d1 <= write_en;
      write_en_d2 <= write_en_d1;
  end
  ```

- Если используется массив для задержки сигналов, то он должен иметь суффикс `_vd`. Это позволит по имени понимать, нужна ли дополнительная индексация при использовании сигнала.

  ```verilog
  localparam int DELAY = 5;

  logic [DELAY-1:0] write_en_vd;

  always_ff @(posedge clk_i) begin
      if (srst_i) begin
          write_en_vd <= '0;
      end else begin
          write_en_vd <= {write_en_vd, write_en};
      end
  end
  ```


- При создании ip-ядер Xilinx надо использовать префикс `ip_` в названии.
- При создании параметризированных ip-ядер Xilinx надо использовать префикс `p_ip_` в названии.

  - Под параметризированными ядрами понимаются ip-ядра, отсинтезированные в Global, а не Out of context, с флагом `is_managed = off`, и врапперами для синтеза и симуляции, в которых осуществляется проброс параметров и всех возможных портов.


### Общие моменты

- Использовать XPM (Xilinx parametrized macro), а если их нет, то параметризированные ip-корки. Не надо создавать новые ip без необходимости.

- Не надо использовать магические константы. Используйте переменные с говорящими названиями и оставляйте комментарии к ним, если это необходимо.

- Если модуль не до конца параметризирован или имеет какие-то ограничения, осуществляйте проверку параметров через $error:

  Если выполнять проверку подобным образом, то сообщение об ошибке будет появляться еще на этапе компиляции.

  ```verilog
  if (BYTE_WIDTH != 8) begin
      $error("BYTE_WIDTH должен быть равен 8!");
  end
  ```

- Директива ``timescale`  задаётся только в файлах тестбенча.

- Не нужно использовать `define`, если задумку можно реализовать с использованием параметров.

- Упаковывайте каналы, фазы, i/q составляющие сигналов (DSP):

  ```verilog
  logic [CHANNEL_NUM-1:0][PHASE_NUM-1:0][1:0][DATA_WIDTH-1:0] data_from_adc;
  ```

- Не используйте отдельные порты модулей для i/q составляющих сигналов (DSP).

### Синтезируемые конструкции

- Используйте синхронные ресеты:
  - Синхронные ресеты должны обозначаться `srst`
  - Асинхронные -  `arst`  - **не используйте без острой необходимости**
- Сбрасывайте только управляющие сигналы, но не шины данных
- Никогда не формируйте клок на комбинационной логике (**помните про импульсные помехи (glitch)**):
  - Используйте соответствующие примитивы и клоковые ресурсы.
- Аналогично предыдущему для асинхронных ресетов.
- Используйте только специализированные always-блоки (_ff, _comb).

  - В одном always_* блоке допускается формировать несколько сигналов только если они имеют общую логику управления.

  - Категорически **запрещается** использовать `variable initialization`:

      - См. `10.5 Variable declaration assignment (variable initialization)` в `IEEE Std 1800-2023`.

  - Выходные сигналы модулей по возможности должны формироваться регистрами, а не комбинационной логикой.

  - Категорически запрещено использовать задержки присвоения в синтезируемых конструкциях:

    ```verilog
    tvalid <= #p_DLY 1'b0;
    ```

  - Не нужно использовать операторы ++, --, a += b; и тд в процессах под клоком, так как они используют блокирующие присвоение.

### Верификация

- Старайтесь выносить верификационную оснастку в конец модуля и окружайте её атрибутами `//synthesis translate_off` и `//synthesis translate_on`.
- Используйте `assert`'ы для проверки значений в симуляции:
  - некорректно заданные управляющие сигналы;
  - переполнений фифо;
  - и т.д.

### Использование пакетов (package)

Как должен выглядеть и называться файл, в котором объявляется пакет:

```verilog
`ifndef MY_PKG_NAME_PKG_SV
`define MY_PKG_NAME_PKG_SV

`include "other_pkg_name_pkg.svh" /* Если вам нужно использовать другой pkg, то вы должны сделать include в compilation
unit space, тем самым наверняка обеспечив корректный порядок компиляции файлов. Package должен быть скомпилирован перед тем, как может быть импортирован */

package my_pkg_name_pkg;
    /* Если вам нужно использовать другой pkg, то делайте операцию import внутри тела вашего
    пакета, а не в compilation unit space*/
    import other_pkg_name_pkg::*;

    localparam int unsigned MAX_NFFT = 32; // какой-то параметр
    localparam int unsigned TOA_WIDTH = 64;

    typedef struct packed {
        logic [TOA_WIDTH-1:0]       toa;
        logic [31:0]                cfar_det;
        logic [15:0]                freq_indx;
        logic [15:0]                indx;
    } header_t;

    typedef struct packed {
        logic [7:0] sub_revision;
        logic [7:0] revision;
        logic [7:0] minor;
        logic [7:0] major;
    } version_t;

endpackage

`endif //MY_PKG_NAME_PKG_SV
```

#### Как следует использовать пакеты в других файлах

- Требуется использовать из пакета один или несколько типов/переменных, каждый из которых будет использоваться один или два раза:

  В данном случае можно обойтись без использования операции импорта:

  ```verilog
  `include "my_pkg_name_pkg.svh"
  
  module my_module #(
      ...
  ) (
      ...
      input  logic [my_pkg_name_pkg::TOA_WIDTH-1:0] toa_i,
      ...
  )
  ...
  endmodule
  ```

- Требуется использовать из пакета один или несколько типов/переменных, каждый из которых будет использоваться несколько раз:

  ```verilog
  `include "my_pkg_name_pkg.svh"
  
  module my_module 
      import my_pkg_name_pkg::TOA_WIDTH;
  #(
      ...
  ) (
      ...
      output logic [TOA_WIDTH-1:0] toa_o, 
      ...
  )
  ...
  logic [TOA_WIDTH-1:0] toa
  ...
  assign toa_o = toa;
  endmodule
  ```

- Требуется использовать почти всё или всё содержимое пакета

  ```verilog
  `include "my_pkg_name_pkg.svh"
  
  module my_module 
      import my_pkg_name_pkg::*;
  #(
      ...
  ) (
      ...
      output header_t header_o,
      ...
  )
  ...
  logic [TOA_WIDTH-1:0] toa;
  ...
  logic header_t header;
  always_comb begin 
      header.toa = toa;
      header.indx = ...;
      ...
  end
  ...
  assign header_o = header;
  endmodule
  ```
