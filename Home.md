*Esta libreria require la libreria FileHelpers (http://www.filehelpers.net/)*

Para utilizar el lector de archivos de asobancaria 2001, simplemente llamas al metodo Leer:

    var res = Lector.Leer(path);

#El metodo devuelve:

##Encabezado Archivo (RecaudoEncabezadoArchivo.cs)
    [FieldFixedLength(2)]
    public int TipoRegistro;

    [FieldFixedLength(10)]
    public string NitEmpresaFacturadora;

    [FieldFixedLength(8)]
    public DateTime FechaDelRecaudo;

    [FieldFixedLength(3)]
    public int CodigoEntidadFinancieraRecaudadora;

    [FieldFixedLength(17)]
    public int NumeroDeCuenta;

    [FieldFixedLength(8)]
    public DateTime FechaDelArchivo;

    [FieldFixedLength(4)]
    public string HoraDeGrabacionDelArchivo;

    [FieldFixedLength(1)]
    public string ModificadorDeArchivo;

    [FieldFixedLength(2)]
    public int TipoDeCuenta;
    
    [FieldFixedLength(107)]
    [FieldOptional]
    public string Reservado;

##Encabezado del lote (RecaudoEncabezadoLote.cs)
     [FieldFixedLength(2)]
     private int _tipoRegistro;
     public int TipoRegistro=> _tipoRegistro;

     [FieldFixedLength(13)]
     private string _codigoDelServicioRecaudado;
     public string CodigoDelServicioRecaudado=> _codigoDelServicioRecaudado;

     [FieldFixedLength(4)]
     private int _numeroDeLote;
     public int NumeroDeLote=> _numeroDeLote;

     [FieldFixedLength(143)]
     [FieldOptional]
     private string _reservado;
     public string Reservado=> _reservado;