
using UnityEngine;
using System.Collections.Generic;

public class player_cover_tracker : MonoBehaviour
{
    public static player_cover_tracker instance;

    [Header("Cover Detection")]
    [SerializeField] private float detection_radius = 2.5f;
    [SerializeField] private float sample_interval = 0.25f;
    [SerializeField] private LayerMask cover_layer_mask = ~0;

    private float total_play_time;
    private float time_in_cover;
    private float last_sample_time;
    private Transform player_transform;

    public float Cover_Usage_Ratio { get; private set; }
    public float Preferred_Cover_Density { get; private set; } = 0.5f;

    private void Awake()
    {
        if (instance == null)
            instance = this;
        else
            Destroy(gameObject);
    }

    private void Start()
    {
        player_transform = GameObject.Find("player")?.transform;
        last_sample_time = Time.time;
        Preferred_Cover_Density = 0.5f;
    }

    private void Update()
    {
        if (player_transform == null)
            return;

        total_play_time += Time.deltaTime;

        if (Time.time >= last_sample_time + sample_interval)
        {
            last_sample_time = Time.time;
            Sample_Cover_Usage();
        }

        Update_Preferred_Density();
    }

    private void Sample_Cover_Usage()
    {
        Collider[] hits = Physics.OverlapSphere(player_transform.position, detection_radius, cover_layer_mask);

        bool near_cover = false;

        foreach (Collider col in hits)
        {
            if (col.transform == player_transform || col.transform.IsChildOf(player_transform))
                continue;

            Rigidbody rb = col.attachedRigidbody;
            if (rb != null || col.gameObject.isStatic)
            {
                near_cover = true;
                break;
            }
        }

        if (near_cover)
            time_in_cover += sample_interval;
    }

    private void Update_Preferred_Density()
    {
        if (total_play_time < 5f)
        {
            Preferred_Cover_Density = 0.5f;
            return;
        }

        Cover_Usage_Ratio = time_in_cover / total_play_time;

        if (Cover_Usage_Ratio > 0.35f)
            Preferred_Cover_Density = Mathf.Lerp(0.5f, 0.15f, (Cover_Usage_Ratio - 0.35f) / 0.4f);
        else if (Cover_Usage_Ratio < 0.15f)
            Preferred_Cover_Density = Mathf.Lerp(0.5f, 0.85f, (0.15f - Cover_Usage_Ratio) / 0.15f);
        else
            Preferred_Cover_Density = 0.5f;

        Preferred_Cover_Density = Mathf.Clamp01(Preferred_Cover_Density);
    }

    public void Reset_Tracker()
    {
        total_play_time = 0f;
        time_in_cover = 0f;
        Cover_Usage_Ratio = 0f;
        Preferred_Cover_Density = 0.5f;
        last_sample_time = Time.time;
    }
}

