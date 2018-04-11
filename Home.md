<?php
class DateFormatter
{
    public function __construct()
    {
    }

    public static function unixToHuman($time)
    {
        $r = date('d', $time) . "/" . date('m', $time) . "/" . date('Y', $time) . " ";

        $h = date('H', $time) . ":" . date('i', $time) ;

        return $r . $h;
    }

    public static function humanToUnix($time)
    {
        $time = str_replace("/", "-", $time);

        $date = new DateTime($time);
        return $date->getTimestamp();
    }

    public static function unixToMysql($time)
    {
        return date("Y-m-d H:i:s", $time);
    }

    public static function mysqlToUnix($time)
    {
        $time = str_replace('-', '', $time);
        $time = str_replace(':', '', $time);
        $time = str_replace(' ', '', $time);

        return  mktime(
            substr($time, 8, 2),
            substr($time, 10, 2),
            substr($time, 12, 2),
            substr($time, 4, 2),
            substr($time, 6, 2),
            substr($time, 0, 4)
        );
    }
}
