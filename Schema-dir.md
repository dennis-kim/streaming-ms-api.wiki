![](https://user-images.githubusercontent.com/50978837/140612045-17bd31db-6209-4ead-9ed3-a10abd65e607.png)


<pre>
<code>
CREATE TABLE `base_dir` (
  `base_dir_id` int(11) NOT NULL AUTO_INCREMENT,
  `dir_name` varchar(30) NOT NULL,
  `dir_path` varchar(100) NOT NULL,
  `contents_depth` tinyint(4) DEFAULT '1',
  `series_depth` tinyint(4) NOT NULL DEFAULT '0',
  `dubbing_check_flag` char(1) NOT NULL DEFAULT 'N',
  `env` char(3) NOT NULL,
  PRIMARY KEY (`base_dir_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
</code>


<code>
INSERT INTO `STREAMING_DB`.`base_dir`
(
`dir_name`,
`dir_path`,
`contents_depth`,
`series_depth`,
`dubbing_check_flag`,
`env`)
VALUES
('드라마','/volume2/drama',1,1,'N','prd'),
('예능','/volume2/예능',1,1,'N','prd'),
('애니메이션','/volume1/animation',2,2,'N','prd'),
('영화','/volume2/movie',2,1,'N','prd'),
('다큐멘터리','/volume1/documentary',1,0,'N','prd'),

('드라마','/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/drama',1,1,'N','dev'),
('예능','/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/예능',1,1,'N','dev'),
('애니메이션','/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/animation',2,2,'N','dev'),
('영화','/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/movie',2,1,'N','dev'),
('다큐멘터리','/Users/dennis/developer/workspace/streaming-ms-batch/sample_dir/documentary',1,0,'N','dev')
;
</code>




<code>
CREATE TABLE `contents` (
  `contents_id` int(11) NOT NULL AUTO_INCREMENT,
  `base_dir_id` int(11) NOT NULL,
  `contents_name` varchar(100) NOT NULL,
  `genre` varchar(45) NOT NULL DEFAULT '-',
  `actors` varchar(150) NOT NULL DEFAULT '-',
  `thumbnail_url` varchar(255) NOT NULL DEFAULT '-',
  `full_path` varchar(200) NOT NULL DEFAULT '',
  `dubbing_flag` char(1) NOT NULL DEFAULT 'N',
  `modify_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`contents_id`),
  KEY `base_dir__contents` (`base_dir_id`),
  CONSTRAINT `base_dir__contents` FOREIGN KEY (`base_dir_id`) REFERENCES `base_dir` (`base_dir_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

</code>

<code>
CREATE TABLE `contents_unidentified` (
  `contents_id` int(11) NOT NULL AUTO_INCREMENT,
  `category` varchar(15) NOT NULL,
  `path` varchar(200) NOT NULL,
  `type` varchar(10) NOT NULL comment 'actors,genre,thumbnail',
  PRIMARY KEY (`contents_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 comment '정보 누락된 컨텐츠';
</code>


</pre>
